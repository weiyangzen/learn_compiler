# Research: sources/gcc/contrib/mark_spam.py

## Purpose
Bulk-marks GCC Bugzilla issues, their creator comments, and their attachments as spam through the Bugzilla REST API.

## Important APIs/Data Structures
The core function is `mark_as_spam(id, api_key, verbose)`. It fetches bug metadata, builds a JSON payload that resolves the issue as `INVALID` in product/component `gcc/spam`, removes all CCs, tags the creator's first comment with `spam`, and rewrites attachments to obvious spam placeholders.

## Control Flow
Argument parsing accepts an API key, an ID range expression, and `--verbose`. For each parsed bug ID, the script GETs the bug, PUTs the bug update, GETs comments to find the creator-authored one to tag, then GETs attachments and PUTs an obsoleted spam replacement for each attachment.

## Dependencies
Depends on Python `requests`, `json`, and `argparse`, plus outbound network access to `https://gcc.gnu.org/bugzilla/rest.cgi/`.

## Integration Points
It is an operational maintenance tool for GCC Bugzilla administrators or moderators with an API key. It integrates directly with Bugzilla state rather than the local source tree.

## Risks
The script performs destructive issue triage with broad side effects and minimal validation, so a wrong range or key can damage legitimate reports. Error handling is shallow, rate limiting is not addressed, and it assumes the creator's first matching comment is the one that should be tagged.

## Test/Build Signals
There are no automated tests in the listed subset. Runtime logging, optional verbose HTTP dumps, and Bugzilla-side response bodies are the only built-in observability.
