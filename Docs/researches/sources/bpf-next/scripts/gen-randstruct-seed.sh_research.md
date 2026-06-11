# Research: sources/bpf-next/scripts/gen-randstruct-seed.sh

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gen-randstruct-seed.sh`
- Purpose: generates a random seed file and a hashed-seed header for randstruct-related builds.
- Important flow: reads 32 bytes from `/dev/urandom` via `od`, writes the hex seed to `$1`, computes `sha256sum`, and writes `#define RANDSTRUCT_HASHED_SEED "..."` to `$2`.
- Dependencies/integration: depends on `od`, `tr`, `sha256sum`, and writable output paths. It is a pure build helper with no validation beyond shell default behavior.
- Risks/study notes: no temp-file or atomic-write handling, no argument count checks, and no hardening around tool availability. The raw seed and hashed seed are deliberately split across two outputs.
