# Research: sources/cargo/.github/ISSUE_TEMPLATE/config.yml

## Purpose
This file configures Cargo's GitHub issue template chooser. It suppresses blank issues and redirects users toward community discussion venues when their request is better handled outside the tracker.

## Important APIs/Data Structures
- `contact_links`: declarative list of alternate support channels shown by GitHub's issue UI.
- Each entry carries `name`, `url`, and `about` fields that control chooser labels and help text.

## Control Flow
- GitHub reads this file before showing issue templates.
- Users selecting `Question` are pointed to the Rust user forum.
- Users selecting `Inspiring Idea` are pointed to the Cargo category on Rust Internals.

## Dependencies
- Depends on GitHub's issue template schema for `config.yml`.
- Depends on external sites staying valid: `users.rust-lang.org` and `internals.rust-lang.org`.

## Integration Points
- Works alongside the other YAML issue forms in `.github/ISSUE_TEMPLATE/`.
- Influences triage load by steering general discussion away from the main issue tracker.

## Risks
- Broken or outdated URLs silently degrade support routing.
- The wording in `about` text sets expectations; unclear copy can send users to the wrong forum.

## Test/Build Signals
- No project build effect.
- Validation signal is GitHub rendering the chooser correctly and offering the two contact links.
