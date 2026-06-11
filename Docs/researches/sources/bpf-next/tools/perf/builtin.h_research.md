# Research: sources/bpf-next/tools/perf/builtin.h

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/builtin.h`
Purpose: shared declarations for perf builtin commands and build-feature reporting.

Important symbols/configuration:
- `struct feature_status` describes a feature name, controlling macro, help tip, and whether it is builtin.
- `supported_features[]` and `feature_status__printf()` are exported for version/help/status reporting.
- Declares all builtin command entrypoints such as `cmd_record`, `cmd_trace`, `cmd_version`.

Dependencies:
- None beyond consumers including it.

Integration role:
- Central command interface header used by `perf.c` and individual builtin implementations.

Risks:
- Signature drift here breaks dispatch/build across many commands.

Study notes:
- This file defines the command surface visible to the main dispatcher.
