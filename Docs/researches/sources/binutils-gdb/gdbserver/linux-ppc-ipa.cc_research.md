# Research: sources/binutils-gdb/gdbserver/linux-ppc-ipa.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-ppc-ipa.cc`
- Purpose: PowerPC in-process agent (IPA) support for fast tracepoints. It maps jump-pad-collected registers back into regcache form, allocates executable jump-pad memory, and maps compact tdesc enum values to full PowerPC target descriptions.
- Important symbols/config:
  - `ppc_ft_collect_regmap[]` describes which collected jump-pad slots correspond to GPR/SPR registers; FPRs are explicitly not collected.
  - `supply_fast_tracepoint_registers` and `get_raw_reg` interpret the jump-pad buffer.
  - `alloc_jump_pad_buffer` uses executable `mmap`; on PPC64 it searches downward from executable base for branch reach, while 32-bit prefers `sbrk(0)`.
  - `get_ipa_tdesc(int idx)` switches over `enum ppc_linux_tdesc` values from the shared header.
- Dependencies/integration:
  - Uses `tracepoint.h`, shared PPC tdesc declarations in `arch/ppc-linux-tdesc.h` and `linux-ppc-tdesc-init.h`, plus `getauxval`.
  - IPA-side counterpart to the more complex `linux-ppc-low.cc` server backend.
- Integration role:
  - Connects the architecture-neutral fast-tracepoint collector ABI to PowerPC-specific register layouts and target descriptions.
  - `initialize_low_tracepoint` eagerly initializes all supported PowerPC tdatas for the IPA process.
- Risks/study notes:
  - Branch reach assumptions are architecture/ABI-sensitive; allocation strategy is part of tracepoint correctness.
  - Collected register set intentionally omits floating-point state, so bytecode/collection logic must tolerate that subset.
  - Shared tdesc enum stability matters because server and IPA communicate via integer indices.
