# Research: sources/binutils-gdb/ld/emulparams/aarch64elf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64elf.sh`
Purpose: Base AArch64 bare-metal ELF emulation parameters. Key config: sources `dt-relr.sh`, sets `ARCH=aarch64`, 64-bit little-endian default format, `SCRIPT_NAME=elf`, `EXTRA_EM_FILE=aarch64elf`, shared/PIE script generation, GOT/PLT sizing, embedded defaults, start symbols, `.ARM.attributes`, and simulator `STACK_ADDR`. Dependencies/integration: consumed by `genscripts.sh` and ld emulation templates; imported by big-endian variants. Risks/study: `NO_SMALL_DATA` and fixed `TEXT_START_ADDR`/`STACK_ADDR` reflect embedded assumptions; `HAVE_DT_RELR` option support is injected from the sourced fragment.
