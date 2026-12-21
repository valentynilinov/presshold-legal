# PressHold Privacy Policy

Effective date: December 17, 2026

Last revised: December 21, 2026

Developer: Valentyn Ilinov (Ilinov Labs)

Contact: valentin.ilinov@gmail.com

## Overview

PressHold is an Atlassian Forge application that helps editorial teams
identify publication embargo conflicts within Jira. It has two parts:

1. A panel on Jira work items.
2. An optional agent, PressHold Editor, in Atlassian Rovo.

## Data PressHold accesses

To check publication timing, PressHold reads the following from Jira,
using the permissions of the person who uses it:

- the key and summary of the selected work item;
- the keys and summaries of its visible, directly linked work items;
- the publication and embargo timestamps written in those summaries.

When the Rovo agent is used, PressHold also receives the work item key and
the optional date and time that the user typed in the chat.

Work item summaries may contain information entered by your team. Do not put
information in summaries that you are not allowed to share with the users of
your Jira site.

## How the data is used

The data is used only to evaluate publication timing and to display the
result. PressHold does not change Jira, does not approve publication, does
not train or fine-tune models, and does not use the data for advertising or
profiling.

## The optional Rovo agent

PressHold Editor is available only where Atlassian Rovo is enabled on your
site. When a user asks it to check a story, the PressHold action reads the
work item as that user and returns a limited result: the story key, the
overall result (HOLD, REVIEW or CLEAR), UTC times, the delay in minutes and,
for each linked item, its key, result and release time. It does not return
the free-form text of summaries or descriptions.

Rovo, including the processing of questions and answers and any
conversation history, is provided by Atlassian under Atlassian's terms,
policies and your organization's settings. PressHold does not control how
Rovo stores or processes conversations, and this policy makes no statement
about that. Embargo times can be sensitive, so site administrators should
review Rovo access settings before enabling the agent. Atlassian states that
organization administrators can deactivate Atlassian's AI features, in which
case Rovo Chat and Agents become unavailable.

Official Atlassian information:

- Rovo overview and FAQ: https://www.atlassian.com/software/rovo
- Atlassian Privacy Policy: https://www.atlassian.com/legal/privacy-policy

## Data storage and retention

PressHold does not operate its own database or servers and does not use Forge
storage. It does not intentionally store personal data or create user
profiles. Selections made in the panel, such as a simulated time, exist only
in your browser window and are lost when you refresh or close it.

Information may still be held by Atlassian, for example in Jira, in Forge
platform logs or in Rovo conversation history. Atlassian's documentation
states that the Forge platform follows Atlassian's standard data retention
and disposal policy. How long Atlassian keeps any particular data is
governed by Atlassian's policies, not by PressHold.

- Forge privacy and security FAQ:
  https://developer.atlassian.com/platform/forge/faq-privacy-security/
- Forge platform overview: https://developer.atlassian.com/platform/forge/

## Data sharing

PressHold does not sell personal data. PressHold's code does not send Jira
content to any service outside the Atlassian platform. The optional Rovo
agent runs on Atlassian's platform, as described above.

## Permissions

PressHold requests read-only access to Jira work data (`read:jira-work`).

## Platform services

Atlassian provides the hosting and platform services, including Forge and
Rovo. Atlassian's privacy policy applies to its platform:
https://www.atlassian.com/legal/privacy-policy

## Changes to this policy

When this policy changes, the revised version is published at this address
with an updated revision date.

## Contact

For privacy questions, contact valentin.ilinov@gmail.com.
