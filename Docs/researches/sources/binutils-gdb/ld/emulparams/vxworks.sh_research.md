# Research: sources/binutils-gdb/ld/emulparams/vxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/vxworks.sh`
Purpose: Shared VxWorks fragment injecting Diab-style init/fini ordering, TLS data/vars sections and symbols, runtime base handling, `_ehdr`/`_edata` symbols, and switching `EXTRA_EM_FILE` to `vxworks`. Dependencies/integration: sourced by many VxWorks emulations to alter both script sections and emulation backend choice. Risks/study: this fragment is high-impact; it unsets `EMBEDDED` and captures previous `EXTRA_EM_FILE` in `VXWORKS_BASE_EM_FILE`.
