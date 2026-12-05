---
title: Graph Relay — Privacy Policy
---

# Graph Relay — Privacy Policy

_Last updated: 2026-12-05_

Graph Relay is provided by **Lingjing Studios** ("we", "us"). This policy explains what the app does with data.

## What the app does

Graph Relay is a read-only Atlassian Forge app that adds:

- an issue panel in Jira, and
- a `trace_impact` tool declared in the app manifest for MCP clients. It handles the same issue data as the panel and is reachable only where the platform exposes the app's MCP endpoint to a supported MCP client; that path is not currently enabled for general use.

For a Jira issue, it retrieves and displays:

- the issue summary, status, assignee, reporter and project key;
- linked external pull requests (name, ID, status, URL, timestamps, provider);
- linked external deployments (name, state, URL, label, timestamps, environment, pipeline, provider);
- the owner teams of the issue's assignee (team ID and display name).

It uses the Atlassian Teamwork Graph and the Jira REST API, always on behalf of the signed-in user (`asUser`). The app can only read data that the user is already allowed to see.

## What we store

**We do not store personal data.** Graph Relay has no database, no key-value store, and no logging of retrieved records. Retrieved data is held in memory only for the duration of a single request and is returned to Jira for display (or, where the app's manifest-declared `trace_impact` tool is exposed to a supported MCP client, returned to that client for the single call). We do not cache data beyond the request, do not build profiles, and do not use analytics or tracking.

The app is hosted on Atlassian's Forge platform and runs on Atlassian infrastructure. Atlassian's own privacy terms apply to the platform itself.

## Sharing

We do not sell, rent, or share data with third parties. We do not transfer data outside the Atlassian platform except as needed to display it to the user who requested it.

## Permissions

The app requests only these read scopes:

- `read:jira-work`
- `read:graph:issue:jira`
- `read:graph:pull-request:external`
- `read:graph:deployment:external`
- `read:graph:user:atlassian`
- `read:graph:team:atlassian`

It performs no writes to Jira or to any Atlassian product.

## Retention and deletion

Because we do not store app data, there is nothing for us to retain or delete. If you uninstall the app, no copy of your data remains with us.

## Children

The app is a developer tool and is not directed at children.

## Changes

If this policy changes, we will update the date at the top of this page.

## Contact

**Lingjing Studios**
weixinbuzheng2019@gmail.com
