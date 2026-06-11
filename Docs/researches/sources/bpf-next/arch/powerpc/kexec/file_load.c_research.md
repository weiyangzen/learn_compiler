# Research: sources/bpf-next/arch/powerpc/kexec/file_load.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/file_load.c`
- Purpose: Small common helpers for PPC kexec file loading, mainly crash cmdline and purgatory symbol setup.
- Important symbols/config:
  - `setup_kdump_cmdline()` prepends `elfcorehdr=0x...` into a new `COMMAND_LINE_SIZE` buffer and preserves NUL termination.
  - `setup_purgatory()` copies the new kernel’s first `SLAVE_CODE_SIZE` bytes into purgatory symbol `purgatory_start` while preserving the purgatory master entry word, then writes `kernel` and `dt_offset` symbols.
- Dependencies/integration:
  - Called from ELF loader / PPC64 purgatory setup path.
  - Uses `kexec_purgatory_get_set_symbol()` as the symbol-patching ABI between C loader and purgatory object.
- Risks:
  - Silent assumptions about slave code layout: first 256 bytes and first word semantics.
  - Cmdline overflow is checked, but callers must free the returned replacement buffer.
- Study notes:
  - This is a good entry point for understanding how purgatory receives runtime parameters.
