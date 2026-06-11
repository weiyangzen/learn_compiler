# Research: sources/bpftrace/.github/workflows/binary.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/binary.yml`
- Purpose: Builds Nix appimage artifacts and uploads them for pushes/releases.
- Important symbols/configuration: Matrix over `ubuntu-latest` and `ubuntu-24.04-arm`, `nix build .?submodules=1#appimage`, upload gated off for PRs.
- Dependencies/integration: Uses Nix installer and FlakeHub cache actions.
- Risks and study notes: Pull requests only validate build, not artifact publication.
