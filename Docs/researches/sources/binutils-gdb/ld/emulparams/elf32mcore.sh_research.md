# Research: sources/binutils-gdb/ld/emulparams/elf32mcore.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32mcore.sh`
Purpose: MCore ELF configuration plus custom long option `--base_file`. Key config: embedded ELF, symmetric NOP workaround, bss symbols, simulator stack, and injected parser/help fragments opening `link_info.base_file`. Dependencies/integration: both script parameters and generated emulation C CLI support live here. Risks/study: option parsing directly opens a file and fatal-errors on failure; spelling uses `--base_file`, not hyphenated form.
