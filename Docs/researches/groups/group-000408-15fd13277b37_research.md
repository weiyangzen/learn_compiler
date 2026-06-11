## `sources/binutils-gdb/gdbserver/linux-mips-low.cc`
- Purpose: MIPS `gdbserver` low layer for Linux. It selects the active target description, maps registers between GDB regcache and Linux `ptrace`, handles software breakpoints, TLS lookup for `libthread_db`, and manages hardware watchpoints across processes/threads.
- Important symbols/config:
  - `mips_target : linux_process_target` overrides register access, PC get/set, breakpoint/watchpoint hooks, and fork/thread lifecycle hooks.
  - `mips_regmap`/`mips_dsp_regmap`, `mips_dsp_regset_bitmap`, `mips_num_regs`, `mips_dsp_num_regs` define ptrace-visible register layout.
  - `have_dsp` is a global feature probe cache; `mips_read_description` chooses `tdesc_mips_*` vs DSP variants by probing `DSP_CONTROL` with `PTRACE_PEEKUSER`.
  - `arch_process_info` caches watch register state and requested watchpoints; `arch_lwp_info` tracks per-thread “watch regs dirty”.
- Dependencies/integration:
  - Relies on `linux-low.h` base hooks, `nat/mips-linux-watch.h` helpers for watch register packing/probing, auto-generated MIPS target descriptions, and `gdb_proc_service.h` for `ps_get_thread_area`.
  - `initialize_low_arch` initializes all MIPS target descriptions and regset metadata; `the_linux_target` exports this backend to gdbserver.
- Integration role:
  - Watchpoints are process-global in the mirror/cache, but pushed lazily per-thread in `low_prepare_to_resume`.
  - Fork handling copies watch mirrors/list state so GDB’s fork model stays consistent across old/new kernels.
  - Register collection/supply helpers bridge 32-bit register views on 64-bit `ptrace` transfers and endian-specific FP/general regset packing.
- Risks/study notes:
  - `have_dsp` is global, so heterogeneous inferiors are not represented independently.
  - Many correctness paths depend on exact target-desc names (`"r0"`, `"pc"`, `"cause"`, etc.); regname drift would break behavior.
  - n32/64-bit ptrace width restrictions are handled explicitly; this file is a good reference for mixed-width register transport logic.
  - `low_stopped_data_addresses` only guesses watchpoint addresses because MIPS lacks low 3 bits in reported fault addresses.

## `sources/binutils-gdb/gdbserver/linux-or1k-low.cc`
- Purpose: Minimal OpenRISC Linux backend for `gdbserver`: target description setup, general register regset handling, software breakpoints, PC access, and TLS lookup.
- Important symbols/config:
  - `or1k_target` only implements the basic Linux hooks needed for register transfer and breakpoints.
  - `or1k_num_regs = 35`; `or1k_regmap` marks PC/orig-r11/syscall-no as unavailable through `PTRACE_PEEKUSER`-style access.
  - `or1k_breakpoint = 0x21000001` defines the trap instruction used for software breakpoints.
  - Single regset entry uses `PTRACE_GETREGSET`/`SETREGSET` with `NT_PRSTATUS`.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `<asm/ptrace.h>`, `elf/common.h`, and `gdb_proc_service.h`.
  - Depends on auto-generated `tdesc_or1k_linux`.
- Integration role:
  - Exposes one `regs_info` with one general regset and a simple `usrregs` map.
  - `initialize_low_arch` initializes the target description and regset info; `the_linux_target` registers the backend.
- Risks/study notes:
  - No custom fetch/store fallback logic beyond the unavailable-register mask; this backend assumes kernel regset support is correct.
  - PC is handled outside `or1k_regmap` via generic `linux_get_pc_32bit`/`linux_set_pc_32bit`.
  - Good “small architecture backend” example: single regset, fixed-width registers, no watchpoint or tracepoint machinery.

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

## `sources/binutils-gdb/gdbserver/linux-ppc-tdesc-init.h`
- Purpose: Shared PPC target-description ABI between `gdbserver` and the in-process agent.
- Important symbols/config:
  - `enum ppc_linux_tdesc` is the compact wire/ABI identifier for PPC register-set variants: base, Altivec, VSX, ISA 2.05/2.07, HTM, and `E500`.
  - Declares `init_registers_*` functions for all auto-generated PowerPC target descriptions, guarded by build mode (`__powerpc64__`, `IN_PROCESS_AGENT`).
- Dependencies/integration:
  - Included by both server-side and IPA-side PPC low files.
  - The enum values are stable ABI, not just internal constants.
- Integration role:
  - Lets gdbserver communicate “which PPC tdesc is active” to IPA without sending a full description.
  - Centralizes declarations for auto-generated tdesc initialization functions.
- Risks/study notes:
  - `PPC_TDESC_CELL` is intentionally retained though unused, to avoid ABI renumbering.
  - Conditional declarations mean some tdatas are only visible in specific build modes; caller assumptions must match compile target.

## `sources/binutils-gdb/gdbserver/linux-riscv-low.cc`
- Purpose: RISC-V Linux `gdbserver` backend with runtime target-description synthesis, regset-based register transfer, breakpoint-size selection for compressed vs standard instructions, and syscall-catch support.
- Important symbols/config:
  - `riscv_target` chooses a `target_desc` at runtime from `riscv_linux_read_features` / `riscv_create_target_description`.
  - `riscv_regsets[]` defines one GPR regset (`NT_PRSTATUS`) plus three optional FP regsets keyed by F/D/Q-state struct size.
  - `riscv_fill_gregset`/`store_gregset` and FP equivalents use regnames (`zero`, `pc`, `ft0`, `fcsr`) from the dynamic `tdesc`.
  - `low_supports_catch_syscall` and `low_get_syscall_trapinfo` expose syscall trapping via register `a7`.
- Dependencies/integration:
  - Uses `linux-low.h`, `tdesc.h`, `nat/riscv-linux-tdesc.h`, `elf/common.h`, `opcode/riscv.h`.
  - No `usrregs` mapping; register access is entirely regset/tdesc driven.
- Integration role:
  - This backend is runtime-feature-driven instead of static: the chosen tdesc reflects ISA features detected from the inferior LWP.
  - Breakpoint kind selection is architecture-aware, distinguishing compressed and uncompressed trap instructions.
- Risks/study notes:
  - `low_cannot_fetch_register` / `low_cannot_store_register` deliberately `gdb_assert_not_reached`; the backend assumes regset paths cover register I/O.
  - Visible code risk: `breakpoint_kind_from_pc` calls `riscv_insn_length (buf.insn == sizeof (riscv_ibreakpoint))`, which looks like a parenthesization/logic bug if literal.
  - Good example of how newer backends avoid fixed target descriptions and rely on runtime tdesc creation.

## `sources/binutils-gdb/gdbserver/linux-s390-ipa.cc`
- Purpose: S/390 IPA support for fast tracepoints: map jump-pad-collected state to regcache layout, choose IPA target descriptions from compact enums, and allocate executable jump-pad buffers.
- Important symbols/config:
  - Multiple `*_ft_collect_regmap[]` arrays encode collected-register layouts for 31-bit/64-bit, vector (`VX`), transactional execution (`TE`), and guarded storage variants.
  - `s390_regmap`/`s390_regnum` are runtime-selected globals set by `get_ipa_tdesc`.
  - `supply_fast_tracepoint_registers` and `get_raw_reg` interpret the raw jump-pad buffer using the selected map.
  - `get_ipa_tdesc(int idx)` switches on `enum s390_linux_tdesc` from the shared header and simultaneously chooses the right raw-reg mapping.
- Dependencies/integration:
  - Uses `tracepoint.h`, `linux-s390-tdesc.h`, `getauxval`, and executable `mmap`.
  - IPA peer of `linux-s390-low.cc`.
- Integration role:
  - Bridges server-selected tdesc indices to IPA register mapping and target descriptions.
  - Buffer allocation strategy differs by ABI: unconstrained on 31-bit, proximity-search below executable on s390x for branch reach.
- Risks/study notes:
  - Visible code risk in `get_raw_reg`: `if (offset >= FT_ACR(0 && offset < FT_PSWM)` appears malformed and likely intended to be a bounded range check.
  - The runtime-selected global `s390_regmap` means the IPA must be initialized against the correct tdesc before any raw register decoding.
  - The regmaps encode partial availability: some features exist in tdatas but are intentionally hidden by `-1` entries for collection ABI compatibility.

## `sources/binutils-gdb/gdbserver/linux-s390-low.cc`
- Purpose: Full Linux S/390 `gdbserver` backend for both 31-bit and 64-bit modes. It chooses target descriptions from HWCAP/regset probes, marshals mixed-width ptrace registers, supports tracepoints/fast tracepoints, and provides separate bytecode emitters for s390 and s390x.
- Important symbols/config:
  - `s390_target` implements register transfer, breakpoint handling, TLS/thread area lookup, fast tracepoint installation, bytecode emission, and IPA tdesc indexing.
  - `s390_regmap` and `s390_regmap_3264` model normal vs “31-bit inferior with high GPRs” register exposure.
  - `s390_regsets[]` includes optional regsets for high GPRs, last-break, system-call, transaction diagnostic block, vector registers, and guarded storage.
  - `low_arch_setup` probes word size (`s390_get_wordsize`), HWCAP bits, and regset availability, then selects among many static tdatas (`linux32`, `linux64v1/v2`, `te`, `vx`, `gs`, etc.) and resizes regsets.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `tracepoint.h`, `ax.h`, `linux-s390-tdesc.h`, ELF/regset headers.
  - Pairs with `linux-s390-ipa.cc` through shared tdesc enums.
- Integration role:
  - Standard debug path: ptrace register access plus careful conversion between 4-byte architectural views and 8-byte ptrace slots for PSW/GPR/orig-gpr.
  - Tracepoint path: emits large architecture-specific jump pads and bytecode helpers, including instruction relocation for PC-relative branches.
  - `get_ipa_tdesc_idx` exports the chosen runtime tdesc to the IPA.
- Risks/study notes:
  - Very stateful feature selection: global `have_hwcap_s390_high_gprs` / `have_hwcap_s390_vx` alter later behavior and regset choice.
  - Register marshalling for 31-bit-on-64-bit kernels is subtle, especially PSW mask/address splitting and paired GPR high/low handling.
  - Fast tracepoint relocation explicitly rejects some branch/call forms and rewrites others; this is a key study area for control-flow patching.
  - Separate emitters for s390 and s390x make this another major architecture backend comparable in complexity to PPC.

## `sources/binutils-gdb/gdbserver/linux-s390-tdesc.h`
- Purpose: Shared S/390 target-description ABI header for server and IPA code.
- Important symbols/config:
  - `enum s390_linux_tdesc` is the compact identifier set for 31-bit, 64-bit, TE, VX, and GS tdesc variants.
  - Declares `init_registers_*` and `tdesc_*` symbols for auto-generated S/390 and S/390X target descriptions, with build-mode guards.
- Dependencies/integration:
  - Included by both `linux-s390-low.cc` and `linux-s390-ipa.cc`.
  - Works like the PPC shared tdesc header: enum values are ABI-significant.
- Integration role:
  - Central contract for mapping active runtime tdescs to an integer index consumable by the in-process agent.
  - Also centralizes declarations of generated register-description initializers.
- Risks/study notes:
  - Conditional compilation differs between `__s390x__` and non-IPA/non-s390x builds, so visibility of declarations depends on how the component is built.
  - Enum stability is important because indices are exchanged across components.

## `sources/binutils-gdb/gdbserver/linux-sh-low.cc`
- Purpose: Small SuperH Linux backend for `gdbserver`, providing target-description setup, general-register fill support, software breakpoints, and PC access.
- Important symbols/config:
  - `sh_target` implements only essential hooks.
  - `sh_regmap` maps 41 SH registers to ptrace/general-register buffer offsets; `MQ` is explicitly omitted and one slot is `-1`.
  - `sh_breakpoint = 0xc3c3` is the 16-bit trap pattern.
  - Single regset entry provides only a fill function for general regs.
- Dependencies/integration:
  - Uses `linux-low.h`, optional `<sys/reg.h>`, `<asm/ptrace.h>`, and auto-generated `tdesc_sh`.
- Integration role:
  - Simple `current_process()->tdesc = tdesc_sh` backend with no optional regset probing, no watchpoints, and no tracepoints.
  - `initialize_low_arch` just initializes the tdesc and regset metadata.
- Risks/study notes:
  - Regset support is asymmetric here: only fill is defined, no store callback.
  - Good baseline for comparison with larger backends: fixed tdesc, fixed-width regs, minimal architecture-specific policy.

## `sources/binutils-gdb/gdbserver/linux-sparc-low.cc`
- Purpose: SPARC64 Linux backend for `gdbserver`, handling register-set packing/unpacking, stack-window register recovery, software breakpoints, and target-description setup.
- Important symbols/config:
  - `sparc_regmap` describes register offsets in ptrace regset buffers; locals/ins (`l0..i7`) are marked `-1` because they live in the stack frame rather than the primary GPR regset.
  - `gregs_ranges[]` and `fpregs_ranges[]` define which logical registers belong to general vs FP regsets.
  - `BIAS = 2047` is the SPARC64 stack-bias constant used when loading/storing windowed registers from memory.
  - `sparc_breakpoint` is a 4-byte trap instruction.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `gdb_proc_service.h`, optional `<sys/reg.h>`, and auto-generated `tdesc_sparc64`.
  - Relies on target memory access (`the_target->read_memory`/`write_memory`) to fetch/store register windows on the inferior stack.
- Integration role:
  - Unlike flat-register architectures, GPR regset marshalling is split: some registers come from ptrace regsets, others are reconstructed from the stack using the current SP plus bias.
  - Exposes two ptrace regsets: general and floating-point.
- Risks/study notes:
  - Correctness depends on the current stack frame being readable and matching SPARC register-window conventions.
  - `low_set_pc` is intentionally omitted; only `low_get_pc` is specialized here.
  - This file is a strong example of architecture backends that must combine regset I/O with live-memory reconstruction.
