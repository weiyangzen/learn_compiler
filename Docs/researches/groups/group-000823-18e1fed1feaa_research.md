## `sources/bpf-next/arch/powerpc/kernel/prom.c`
Purpose: early PowerPC device-tree consumption after `prom_init()`, rebuilding memblock state, parsing `/chosen` and CPU nodes, and translating firmware feature bindings into kernel CPU/MMU feature flags.

Important symbols/configuration: `early_init_devtree()` is the main entry; `move_device_tree()` relocates the FDT if it conflicts with memory limits, initrd, or crashkernel; `early_init_dt_scan_cpus()` derives `boot_cpuid`, `boot_cpu_hwid`, SMT state, and per-CPU feature bits; `ibm_pa_features[]` and `ibm_pi_features[]` map firmware bitfields onto `cur_cpu_spec`; `early_init_dt_add_memory_arch()` and `early_reserve_mem()` shape memblock. Heavy `CONFIG_*` gating changes SLB, TM, pseries DRMEM, radix/hash MMU, relocatable boot, initrd, and crash dump paths.

Dependencies/integration: depends on generic OF/FDT helpers, memblock, PowerPC CPU feature tables, firmware-specific scanners (`rtas`, `opal`, ultravisor, fadump), and later MMU/SMP init. It consumes DT properties authored earlier by `prom_init.c`, especially `/chosen` properties like `linux,memory-limit`, `linux,tce-alloc-*`, initrd, and crashkernel metadata.

Risks: lots of early-boot global state mutation with ordering constraints; feature clearing logic in `scan_features()` is subtle; CPU/thread counting assumes DT CPU encoding matches SMP setup; `memory_limit` and memblock truncation can silently change usable RAM; bad DT properties can misconfigure SMT, boot CPU mapping, or reserved ranges.

Study notes: follow `early_init_devtree()` top-to-bottom as the boot sequence; compare DT properties written in `prom_init.c` with readers here; `cpu_to_chip_id()` caches per-core chip IDs via `threads_per_core`, so topology assumptions matter.

## `sources/bpf-next/arch/powerpc/kernel/prom_entry_64.S`
Purpose: 64-bit trampoline for entering Open Firmware/PROM code that runs in 32-bit mode and returning safely to the kernel.

Important symbols/configuration: `_GLOBAL(enter_prom)` saves LR, stack, caller-sensitive high halves, CR/MSR, switches SRR0/SRR1 to firmware entry, and returns via label `1`; `CONFIG_PPC_BOOK3E_64` changes the MSR/RFI path; `FIXUP_ENDIAN`, `SAVE_GPR`, `SAVE_NVGPRS`, and `RFI_TO_KERNEL` are architecture macros.

Dependencies/integration: called only by `call_prom()` in `prom_init.c`; relies on PowerPC exception/MSR conventions and shared stack frame offsets from asm headers.

Risks: any register-save omission or endian/MSR mistake corrupts boot irrecoverably; comments note PROM clobbers upper 32 bits, so the save set is ABI-critical.

Study notes: this is the lowest-level contract behind all OF calls on ppc64; read it together with `call_prom()`.

## `sources/bpf-next/arch/powerpc/kernel/prom_init.c`
Purpose: pre-MMU/early boot Open Firmware client implementation. It queries and mutates the live OF tree, allocates early memory, instantiates RTAS/SML/TCE tables, fixes broken firmware trees, flattens the OF tree into an FDT, then jumps into common kernel entry.

Important symbols/configuration: `call_prom()`/`call_prom_ret()` are the only OF call sites; `prom_init()` is the top-level flow; `prom_init_mem()`, `alloc_up()`, `alloc_down()`, and `reserve_mem()` implement a bespoke early allocator; `flatten_device_tree()` builds the final FDT; `prom_send_capabilities()` negotiates pseries client architecture vectors; `prom_hold_cpus()` parks secondaries; many platform fixups patch known-bad firmware trees. `__prombss` keeps all mutable state in `.bss.prominit`, and `__NO_FORTIFY` plus local string helpers avoid pulling in external symbols.

Dependencies/integration: tightly coupled to OF client services, `enter_prom`, relocation code, secondary-hold assembly, RTAS/ultravisor/hypervisor interfaces, and the later `prom.c` readers of `/chosen` properties. `prom_init_check.sh` exists specifically to constrain this file’s link-time dependencies.

Risks: extremely high boot fragility and architecture ABI sensitivity. Memory allocation and reservation are manual; platform-specific fixups rely on hard-coded node paths and property formats; capability negotiation and secure guest flow are firmware-contract heavy; string/memory helpers intentionally reimplement libc-like routines, so subtle bugs here are boot blockers.

Study notes: the most useful reading order is `prom_init()` then `early_cmdline_parse()`, `prom_init_mem()`, `prom_instantiate_rtas()/prom_initialize_tce_table()`, `fixup_device_tree()`, `flatten_device_tree()`. The file’s main theme is “do everything that requires OF before OF is quiesced”.

## `sources/bpf-next/arch/powerpc/kernel/prom_init_check.sh`
Purpose: post-build guardrail for `prom_init.o`, ensuring early boot code does not accumulate unexpected external references or writable sections outside its constrained model.

Important symbols/configuration: computes a symbol whitelist, with special handling for KASAN-renamed memintrinsics; rejects undefined symbols not in `WHITELIST`; also rejects non-empty `.data`, `.bss`, and `.init.data` sections in `prom_init.o`.

Dependencies/integration: invoked by the build system with `nm` and `objdump`; enforces the design assumptions documented in `prom_init.c`.

Risks: whitelist drift can block valid changes or, if loosened carelessly, allow boot-time coupling regressions; section checks are coarse but intentional.

Study notes: this script explains many coding patterns in `prom_init.c`, especially local helper duplication and `.prominit` section discipline.

## `sources/bpf-next/arch/powerpc/kernel/prom_parse.c`
Purpose: helper to decode PowerPC DMA window properties from OF nodes.

Important symbols/configuration: `of_parse_dma_window()` reads bus number, DMA address cells, and size cells using `ibm,#dma-address-cells`/`ibm,#dma-size-cells` overrides, falling back to standard OF cell counts.

Dependencies/integration: uses generic OF property APIs and `of_read_number`; intended for drivers/platform code interpreting PowerPC-specific DMA windows.

Risks: assumes the caller passes a valid `dma_window` pointer and enough cells; no explicit length validation here.

Study notes: small but important OF parsing shim; the PowerPC-specific `ibm,#dma-*` precedence is the key behavior.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/Makefile`
Purpose: build composition for PowerPC ptrace/regset support.

Important symbols/configuration: always builds `ptrace.o`, `ptrace-view.o`, `ptrace-fpu.o`; conditionally selects compat, VSX, Altivec, SPE, TM, and advanced debug implementations. Fallback objects `ptrace-novsx.o` and `ptrace-noadv.o` supply stubs/alternate behavior when features are disabled. `CFLAGS_ptrace-view.o` injects `UTS_MACHINE`.

Dependencies/integration: maps kernel config to which ptrace backends define shared symbols declared in `ptrace-decl.h`.

Risks: symbol-provider split means config mismatches can cause duplicate or missing implementations if edited incorrectly.

Study notes: this Makefile is the dispatch table for the ptrace subtree; read it before interpreting conditional declarations in `ptrace-decl.h`.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-adv.c`
Purpose: ptrace/hwdebug backend for CPUs with PowerPC advanced debug registers (DBCR/IAC/DAC/DVC).

Important symbols/configuration: `user_enable_single_step()` / `user_enable_block_step()` manipulate `dbcr0` and `MSR_DE`; `ppc_gethwdinfo()` exposes hardware capabilities from `CONFIG_PPC_ADV_DEBUG_*`; `ptrace_set_debugreg()` emulates legacy single-DABR-style access over DAC state; `ppc_set_hwdebug()` and helpers manage instruction and data breakpoints, including range/mask modes when configured.

Dependencies/integration: wired into generic ptrace entry points in `ptrace.c`; depends on debug register layout in `thread_struct`, `struct ppc_hw_breakpoint`, and macros like `DBCR_ACTIVE_EVENTS`, `dbcr_iac_range()`, and `dbcr_dac()`.

Risks: slot allocation and range pairing rules are subtle; several paths assume `child->thread.regs` is valid when updating `MSR_DE`; hardware capability macros heavily change semantics; the legacy debugreg ABI only exposes a reduced view.

Study notes: distinguish three APIs: legacy `PTRACE_{GET,SET}_DEBUGREG`, modern `PPC_PTRACE_*HWDEBUG`, and internal single-step controls.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-altivec.c`
Purpose: Altivec/VMX regset implementation for ptrace and core-note export.

Important symbols/configuration: `vr_active()` reports availability based on `used_vr`; `vr_get()` and `vr_set()` marshal 32 vector registers plus `vscr` and `vrsave` into the historical ABI layout; `BUILD_BUG_ON()` enforces contiguous in-memory layout.

Dependencies/integration: used by `REGSET_VMX` entries in `ptrace-view.c`; depends on `flush_altivec_to_thread()` and thread VMX state layout.

Risks: ABI layout is fixed and intentionally odd (`vrsave` only low word); any structure layout change must preserve compile-time assumptions.

Study notes: this file preserves compatibility with old PPC32 ptrace and signal formats, not just native kernel layout.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-decl.h`
Purpose: shared declarations, enum indices, and feature-dependent constants for the ptrace/regset implementation set.

Important symbols/configuration: `MSR_DEBUGCHANGE` defines which MSR bits userspace may alter, switching to zero when advanced debug regs are present; `PT_MAX_PUT_REG` differs on PPC32 vs PPC64; `enum powerpc_regset` indexes the regset tables; prototypes declare whichever backend object files the Makefile selects.

Dependencies/integration: included across all ptrace source files; its enum ordering must match regset arrays in `ptrace-view.c`.

Risks: declaration/config skew can create ODR-style build failures or mismatched regset indexing.

Study notes: treat this as the ABI/control-plane header for the ptrace subtree.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-fpu.c`
Purpose: legacy single-register FPR access helpers used by `PTRACE_PEEKUSR`/`POKEUSR`.

Important symbols/configuration: `ptrace_get_fpr()` and `ptrace_put_fpr()` handle one FPR or `FPSCR`; on PPC32 the passed index addresses 32-bit words, while PPC64 copies `long` chunks out of `TS_FPR()` storage. `CONFIG_PPC_FPU_REGS` gates real access vs zero/no-op behavior.

Dependencies/integration: called from `ptrace.c` and `ptrace32.c`; separate from bulk regset code.

Risks: relies on index arithmetic matching UAPI register numbering; comments note PPC32 word-based indexing, which is easy to misuse.

Study notes: this file exists because old ptrace register peeks do not use the newer regset path.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-noadv.c`
Purpose: ptrace/hwdebug backend for CPUs without advanced debug regs, using MSR stepping bits and generic hw-breakpoint/DABR-style facilities.

Important symbols/configuration: single-step helpers toggle `MSR_SE`/`MSR_BE`; `ppc_gethwdinfo()` reports watchpoint-only capabilities and DAWR/ARCH_31 feature bits; `ptrace_set_debugreg()` emulates one DABR over `arch_hw_breakpoint` and optional perf breakpoints; `ppc_set_hwdebug()` allocates watchpoints via `nr_wp_slots()`.

Dependencies/integration: alternative provider to `ptrace-adv.c`; depends on generic hw-breakpoint infrastructure when `CONFIG_HAVE_HW_BREAKPOINT` is on, otherwise falls back to thread-local breakpoint metadata.

Risks: ABI exposes only a simplified interface even when hardware supports multiple slots; dual implementations under `CONFIG_HAVE_HW_BREAKPOINT` vs not can diverge; address/type validation is conservative but nontrivial.

Study notes: compare with `ptrace-adv.c` to see how the same ptrace API is mapped onto very different hardware models.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-novsx.c`
Purpose: FPR regset implementation when VSX is not enabled.

Important symbols/configuration: `fpr_get()`/`fpr_set()` expose 32 FPRs plus `FPSCR`; with real FPU support they copy `thread_fp_state` directly after compile-time layout checks; otherwise reads return zeros from `empty_zero_page` and writes succeed as no-ops.

Dependencies/integration: selected by the Makefile when `CONFIG_VSX != y`; used by `REGSET_FPR` entries in `ptrace-view.c`.

Risks: behavior differs significantly from the VSX build, especially the direct struct copy assumption and dummy zero-page path without FPU regs.

Study notes: the no-VSX path is simpler because FPR state is contiguous and does not share storage with VSX low halves.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-spe.c`
Purpose: SPE regset support for embedded PowerPC signal/ptrace access.

Important symbols/configuration: `evr_active()` uses `used_spe`; `evr_get()`/`evr_set()` marshal 32 EVRs plus `acc` and `spefscr`; `BUILD_BUG_ON()` enforces `acc`/`spefscr` adjacency in `thread_struct`.

Dependencies/integration: exposed as `REGSET_SPE` in `ptrace-view.c`; depends on `flush_spe_to_thread()` and SPE-specific thread fields.

Risks: ABI depends on exact thread field layout; partial writes use `user_regset_copyin()` ranges and need the structure offsets to remain stable.

Study notes: another example of regset code encoding a userspace layout that is not identical to the in-kernel structure.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-tm.c`
Purpose: regset support for transactional memory checkpointed state and TM-specific SPRs.

Important symbols/configuration: `flush_tmregs_to_thread()` snapshots live TM state for current tasks; `tm_*_active/get/set` families expose checkpointed GPR/FPR/VMX/VSX state, TM SPRs (`TFHAR`, `TEXASR`, `TFIAR`), and checkpointed `TAR/PPR/DSCR`; functions generally return `-ENODEV` if the CPU lacks TM and `-ENODATA` if the task is not currently transactional.

Dependencies/integration: tied to `CONFIG_PPC_TRANSACTIONAL_MEM`, `cpu_has_feature(CPU_FTR_TM)`, TM reclaim/save helpers, and regset table entries in `ptrace-view.c`.

Risks: correctness depends on flushing all relevant live state in the right order; active-vs-inactive transaction checks are pervasive; some setters selectively preserve MSR/debug semantics rather than bluntly copying raw register images.

Study notes: the key mental model is “current live state” vs “checkpointed abort state”; the file handles only the latter ABI.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-view.c`
Purpose: core regset/view implementation for PowerPC native and compat ptrace, including register name/offset lookup and per-feature regset tables.

Important symbols/configuration: `regoffset_table[]`, `regs_query_register_offset()`, and `regs_query_register_name()` support textual register lookup; `ptrace_get_reg()`/`ptrace_put_reg()` implement single-register access with special handling for synthetic MSR/DSCR/SOFTE semantics; `native_regsets[]` and `compat_regsets[]` define the exported ELF note/regset ABI; `task_user_regset_view()` selects native vs compat at runtime.

Dependencies/integration: central dispatcher for helpers from `ptrace-fpu.c`, `ptrace-altivec.c`, `ptrace-vsx.c`, `ptrace-spe.c`, `ptrace-tm.c`, and config-specific regsets; relies on `membuf`, `user_regset_copyin`, nospec helpers, and many thread fields.

Risks: this is ABI-heavy code. Offsets, regset indices, and special cases like `SOFTE` and AMR masking must remain stable; there is a suspicious-looking `ebb_set()` guard that returns `-ENODATA` when `used_ebb` is true, unlike the getter’s logic, worth reviewing.

Study notes: read the regset arrays as the user-visible contract. The compat half reuses many native helpers but changes GPR width/packing rules.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-vsx.c`
Purpose: FPR and VSX regset support when VSX is enabled.

Important symbols/configuration: `fpr_get()`/`fpr_set()` copy via a temporary 33-entry buffer because FPR state is intertwined with VSX storage; `vsr_active()` depends on `used_vsr`; `vsr_get()`/`vsr_set()` expose only the lower 32 VSX registers’ low 64-bit halves, expecting callers to combine FPR and VMX state for the full picture.

Dependencies/integration: selected instead of `ptrace-novsx.c`; uses `flush_tmregs_to_thread()`, `flush_fp_to_thread()`, `flush_altivec_to_thread()`, and `flush_vsx_to_thread()` to normalize live state before access.

Risks: partial VSX ABI is non-obvious; callers need multiple regsets for complete state. The temporary-buffer copy model is safer than struct aliasing but easier to desynchronize from layout expectations.

Study notes: the leading comment is literal: VSX regset alone is incomplete.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace.c`
Purpose: top-level PowerPC ptrace syscall backend plus syscall entry/exit tracing hooks.

Important symbols/configuration: `arch_ptrace()` dispatches legacy requests, regset copy requests, debug register operations, and PowerPC-specific hwdebug ioctls; `ptrace_disable()` clears stepping on detach; `do_syscall_trace_enter()` sequences ptrace, seccomp, tracepoints, and audit, with explicit ABI handling for `r3` vs `orig_gpr3`; `do_syscall_trace_leave()` handles exit tracepoints and syscall-exit ptrace notifications; `pt_regs_check()` compile-time validates `pt_regs`, `user_pt_regs`, and UAPI offsets.

Dependencies/integration: sits between generic kernel ptrace/seccomp/audit code and the PowerPC-specific regset/helper files; relies on `user_ppc_native_view` and register constants from UAPI.

Risks: syscall tracing order is ABI-sensitive; comments explicitly document the register contract visible to tracers. `pt_regs_check()` is critical build-time protection against silent ABI drift.

Study notes: this file is the control path; the register marshaling details live mostly in `ptrace-view.c` and feature-specific helpers.

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace32.c`
Purpose: compat ptrace implementation for 32-bit tracers/processes on 64-bit kernels, including mixed-width peek/poke operations.

Important symbols/configuration: `compat_arch_ptrace()` handles 32-bit access to process memory, 32-bit views of GPR/FPR state, and special `*_3264` requests that let a 32-bit debugger inspect 64-bit tasks; `FPRNUMBER/FPRHALF/FPRINDEX` compute 32-bit-word addressing into 64-bit FPR storage.

Dependencies/integration: delegates many operations to `arch_ptrace()` and shared helpers like `ptrace_get_reg()`/`ptrace_put_reg()` and `task_user_regset_view(current)`.

Risks: width-splitting logic is delicate, especially odd/even 32-bit halves of 64-bit registers; some semantics depend on the current task’s view selection, not only the child’s architecture.

Study notes: this file is mainly ABI shimming; compare its `PTRACE_PEEKUSR[_3264]` behavior with native `arch_ptrace()`.

## `sources/bpf-next/arch/powerpc/kernel/reloc_32.S`
Purpose: self-relocation routine for 32-bit PowerPC kernels, applying dynamic RELA relocations before normal execution.

Important symbols/configuration: `_GLOBAL(relocate)` scans `.dynamic` for `DT_RELA`, `DT_RELASZ`, and `DT_RELAENT`; supports `R_PPC_RELATIVE`, `R_PPC_ADDR16_LO`, `R_PPC_ADDR16_HI`, and `R_PPC_ADDR16_HA`; computes runtime-to-link and final relocation offsets, applies patches, and flushes dcache/icache for modified instructions.

Dependencies/integration: used during early relocated boot before full runtime is available; references linker-defined symbols like `__dynamic_start`, `__rela_dyn_start`, `__dynamic_symtab`, and `_stext`.

Risks: only a narrow relocation subset is supported; symbol handling contains a GNU ld local-symbol workaround; instruction/data cache maintenance is mandatory and architecture-sensitive.

Study notes: this file explains why early boot code avoids assumptions about final link addresses on PPC32.

## `sources/bpf-next/arch/powerpc/kernel/reloc_64.S`
Purpose: 64-bit kernel self-relocator for early boot.

Important symbols/configuration: `_GLOBAL(relocate)` finds `.dynamic` relocation metadata, computes the final relocation delta, and applies `R_PPC64_RELATIVE` and `R_PPC64_UADDR64` relocations across `.rela.dyn`.

Dependencies/integration: uses linker-provided section symbols and is called before higher-level boot code assumes final addresses; simpler than the 32-bit version because only two relocation types are handled and no explicit icache flush loop is needed in this code path.

Risks: relocation-type coverage is intentionally limited; any new early relocation need would require assembly updates.

Study notes: compare with `reloc_32.S` for the shared algorithm and narrower ppc64 relocation surface.

## `sources/bpf-next/arch/powerpc/kernel/rethook.c`
Purpose: PowerPC return-hook trampoline used by rethook/kprobes to intercept function returns.

Important symbols/configuration: inline assembly defines `arch_rethook_trampoline` as `nop; blr`; `trampoline_rethook_handler()` invokes `rethook_trampoline_handler()` from a kprobe pre-handler; `arch_rethook_prepare()` saves the original link register and stack frame, then rewrites `regs->link` to the trampoline; `arch_rethook_fixup_return()` repairs `nip` and `link` differently for trap-based vs optprobe-based return paths; `arch_init_kprobes()` registers the trampoline kprobe.

Dependencies/integration: depends on kprobes infrastructure and generic rethook core; uses PowerPC calling convention (`link`, `gpr[1]`, `nip`) directly.

Risks: return-address repair is architecture- and probe-path-specific; the `orig_ret_address - 4` adjustment is subtle and tied to kprobe instruction emulation semantics.

Study notes: the core idea is LR rewriting rather than stack patching alone; the comments around the two return paths are the most important part.
