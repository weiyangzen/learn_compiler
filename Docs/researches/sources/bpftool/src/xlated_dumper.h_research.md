# Research: sources/bpftool/src/xlated_dumper.h

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/xlated_dumper.h`
- Purpose: Declares disassembly support data structures and APIs.
- Important symbols/configuration: `struct kernel_sym`, `struct dump_data`, and the `dump_xlated_*` plus kernel symbol helper declarations.
- Dependencies/integration: Shared contract between `prog.c` and `xlated_dumper.c`.
- Risks and study notes: `dump_data` bundles both symbol and BTF/function-line metadata, so callers must populate only the fields their output mode needs.
