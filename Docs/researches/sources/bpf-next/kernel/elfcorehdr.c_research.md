# Research: sources/bpf-next/kernel/elfcorehdr.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/elfcorehdr.c`
- Purpose: parses and stores crash kernel ELF core header location/size from the `elfcorehdr=` boot parameter.
- Important symbols/config: exported `elfcorehdr_addr` initialized to `ELFCORE_ADDR_MAX`, `elfcorehdr_size`, parser `setup_elfcorehdr()` registered with `early_param`.
- Dependencies/integration: uses `memparse()` and is compiled under crash-dump support so other code can detect kdump/capture-kernel boot state.
- Risks/study notes: syntax supports either `offset` or `size@offset`; parser only validates that some text was consumed, so semantic validation is deferred elsewhere.
