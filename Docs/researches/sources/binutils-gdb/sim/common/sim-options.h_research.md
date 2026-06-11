# Research: sources/binutils-gdb/sim/common/sim-options.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-options.h`
- Purpose: types and APIs for registering simulator options and handlers.
- Important symbols: `OPTION_HANDLER`, `DECLARE_OPTION_HANDLER`, `OPTION`, `OPTION_START`, `OPTION_VALID_P`, `OPTION_LIST`, `sim_add_option_table`, parsing/help/version APIs.
- Dependencies: `getopt.h`, simulator/module types.
- Integration role: contract used by modules like memory, hardware, model, and profile to publish options into the shared parser.
- Risks: `OPTION` aliasing rules (`doc == NULL`, hidden entries, shared `opt.val`) are subtle and easy to misuse.
- Study notes: comments here are the authoritative explanation for how synonyms and documentation rendering work.
