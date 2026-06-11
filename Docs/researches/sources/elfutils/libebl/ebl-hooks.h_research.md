# Research: sources/elfutils/libebl/ebl-hooks.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libebl/ebl-hooks.h`
Defines the backend hook surface for `struct ebl`: relocation queries, naming, note decoding, unwind/register hooks, perf-sample mapping, symbol resolution, and destructor. This is the contract architecture-specific backends must implement or inherit defaults for; integration-wise it is the ABI between generic libebl wrappers and per-machine init functions.
