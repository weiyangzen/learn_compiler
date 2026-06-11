# Research: sources/binutils-gdb/gdbserver/linux-ppc-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-ppc-low.cc`
- Purpose: Full Linux/PowerPC `gdbserver` backend. It handles target-description selection from HWCAP/regset probes, ptrace register marshalling, software breakpoints, tracepoints, fast tracepoint jump-pad generation, and PowerPC bytecode emission for agent expressions.
- Important symbols/config:
  - `ppc_target` overrides a large surface: register transfer, breakpoint insertion/removal, tracepoint support, fast tracepoint installation, bytecode emitter selection, IPA tdesc indexing, TLS/thread-area lookup.
  - `ppc_regmap` / `ppc_regmap_e500` encode 32/64-bit ptrace register offsets; 32-bit SPE changes the mapping and available registers.
  - `ppc_regsets[]` enumerates many optional regsets: VR, VSX, EVR, PPR, DSCR, TAR, PMU, EBB, HTM checkpointed sets, etc.
  - `low_arch_setup` probes `linux_get_hwcap*`, `ppc_check_regset`, and feature bits to build `ppc_linux_features`, select the matching `tdesc`, and resize/enable regsets dynamically.
- Dependencies/integration:
  - Heavy coupling to `linux-low.h`, PPC Linux common/tdesc helpers, `nat/ppc-linux.h`, `nat/linux-ptrace.h`, `tracepoint.h`, and `ax.h`.
  - Shares ABI enum/init declarations with IPA via `linux-ppc-tdesc-init.h`.
- Integration role:
  - Standard debugging path: register access, breakpoint support, thread area lookup.
  - Advanced path: fast tracepoints and in-inferior bytecode execution. The file contains instruction encoders, branch relocation, and separate emitters for 32-bit, PPC64 ELFv1, and PPC64 ELFv2.
  - `get_ipa_tdesc_idx` bridges the chosen runtime `tdesc` to the compact enum consumed by the IPA library.
- Risks/study notes:
  - Large amount of ABI-sensitive logic: endian handling, 32/64-bit register slots, SPE vs non-SPE, ELFv1 OPD vs ELFv2 direct calls, VSX/Altivec/HTM optional state.
  - Regset sizes are mutated globally in `low_arch_setup`; behavior depends on probing order and current inferior features.
  - Fast tracepoint relocation has explicit range limits and instruction-class restrictions; failures are surfaced as install-time errors.
  - This is one of the densest architecture backends in gdbserver; useful study targets are `low_arch_setup`, `install_fast_tracepoint_jump_pad`, and `emit_ops()`.
