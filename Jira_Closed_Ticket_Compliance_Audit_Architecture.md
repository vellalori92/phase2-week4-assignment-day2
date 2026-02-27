# Jira Closed-Ticket Compliance Audit Agent

## 1. Overview

This document defines the architecture and automation workflow for a
Closed-Ticket Compliance Audit Agent in Jira Cloud.

Scope: - Audit only CLOSED tickets - Issue Types: Story, Task, Bug - All
Projects - Weekly scheduled audit - Post-closure governance validation

------------------------------------------------------------------------

## 2. Audit Validation Rules

A Closed ticket will FAIL audit if it meets ANY of the following:

1.  No Worklog ever added
2.  No Comments ever added
3.  No Code Check-in (Bitbucket integration):
    -   No Commit
    -   No Branch
    -   No Pull Request
    -   No Merged PR

------------------------------------------------------------------------

## 3. Audit Output Actions (If Failed)

If ticket fails compliance:

-   Add Labels:
    -   no-worklog
    -   no-comment
    -   no-code
-   Update Custom Field:
    -   Audit Result = FAILED
-   Add Comment: @Scrum Master "Closed ticket failed compliance audit.
    Please review."

------------------------------------------------------------------------

## 4. Weekly Automation Design

Trigger: - Scheduled (Weekly)

JQL Scope:

project is not EMPTY AND issuetype in (Story, Task, Bug) AND status =
Closed

------------------------------------------------------------------------

## 5. High-Level Architecture

  -----------------------------
  Jira Cloud Automation (Weekly
  Scheduled Trigger)

  -----------------------------

              |
              v

  -----------------------------
  Fetch Closed Tickets (JQL)

  -----------------------------

              |
              v

  -----------------------------
  Compliance Evaluation Layer -
  Check Worklog - Check
  Comments - Check Dev Panel

  -----------------------------

              |
        +-----+-----+
        |           |
        v           v
     PASS        FAIL
        |           |
        v           v

Do Nothing +---------------------- \| Add Labels \| \| Update Audit
Result \| \| Tag Scrum Master \| +----------------------

------------------------------------------------------------------------

## 6. Compliance Categorization Matrix

  Failure Type   Condition
  -------------- -----------------
  no-worklog     worklog = 0
  no-comment     comments = 0
  no-code        dev panel empty

------------------------------------------------------------------------

## 7. Governance Model

-   Post-closure validation only
-   No auto-reopen
-   No auto-close logic
-   No reporter notification
-   Scrum Master visibility only

------------------------------------------------------------------------

## 8. Future Enhancements (Optional)

-   Dashboard for Audit Failures
-   Monthly compliance report
-   Compliance scoring per team
-   SLA-based audit metrics

------------------------------------------------------------------------

END OF DOCUMENT
