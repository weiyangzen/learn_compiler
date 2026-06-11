# Research: sources/binutils-gdb/bfd/cpu-cris.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-cris.c`
Purpose: defines CRIS default/v32/common-v10-v32 architectures with a custom “lowest common denominator” compatibility function. Important symbols: `get_compatible`, `bfd_cris_arch`, `bfd_cris_arch_v32`, and `bfd_cris_arch_compat_v10_v32`. Dependencies/integration: pure arch metadata, but compatibility is shaped around linker/GDB behavior noted in comments. Risks/study notes: the disabled `#if 0` block documents a longstanding semantic mismatch between “warning” and “error” compatibility flows in the wider toolchain.
