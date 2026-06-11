# Research: sources/binutils-gdb/ld/emulparams/elf32_tic6x_le.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_le.sh`
Purpose: Core TIC6X ELF configuration with DSBT/GOT/exception-table handling. Key config: shared-script generation, target-dependent `TEXT_START_ADDR`, special `.got` for uClinux, `__c6xabi_DSBT_BASE`, named near/far data sections, C6X exception tables, optional heap/stack sections for `*-elf`, attributes section. Dependencies/integration: base for several TIC6X variants and ABIs. Risks/study: behavior branches on `$target` and `${RELOCATING-0}`; DSBT and near/far section naming are ABI-significant.
