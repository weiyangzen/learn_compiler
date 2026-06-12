# Research: sources/distcc/.github/FUNDING.yml

## Purpose
This file declares sponsorship links for GitHub’s funding UI. It is project metadata rather than executable code.

## Important APIs/Data Structures
- YAML scalar keys for funding providers.
- Active entries are `github: sourcefrog` and `ko_fi: poolie`.
- Commented template keys document other supported platforms.

## Control Flow
There is no runtime control flow. GitHub ingests the YAML and renders funding links in repository surfaces that support sponsorship metadata.

## Dependencies
- GitHub repository metadata processing.
- YAML parsing on GitHub’s side.

## Integration Points
- Integrates with GitHub’s funding banner and repository sponsor affordances.
- Has no build or code-path effect inside distcc itself.

## Risks
- Stale or incorrect usernames would create broken sponsor links.
- Because it is non-code metadata, drift is easy to miss without repository UI checks.

## Test/Build Signals
No build or test signal exists locally. Validation is effectively whether GitHub accepts the file and renders the expected funding links.
