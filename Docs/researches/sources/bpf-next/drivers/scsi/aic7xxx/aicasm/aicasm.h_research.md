# Research: sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.h`
- Purpose: shared declarations for the assembler front-end, including include-path tracking, global state, and constructors for instructions/scopes/critical sections.
- Important symbols/config: `path_entry`, `include_type`, globals like `search_path`, `scope_stack`, `patch_functions`, `prefix`, `patch_arg_list`, `versions`, `src_mode`, `dst_mode`.
- Dependencies/integration: pulls in local BSD queue macros from `../queue.h`; shared by assembler implementation, parser, macro expander, and symbol logic.
- Risks/study notes: many parser/runtime globals are declared here, reinforcing that `aicasm` is a classic single-process, single-parse global-state tool rather than a reentrant library.
