## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi.c`
- Purpose and integration: central RISC-V KVM SBI dispatcher/state manager. It owns the extension registry `sbi_ext[]`, userspace-forward path, system-reset/reset-state helpers, `KVM_ONE_REG` exposure for extension enablement/state, and the main `kvm_riscv_vcpu_sbi_ecall()` execution path.
- Key symbols/config/deps/risks: `CONFIG_RISCV_SBI_V01` and `CONFIG_RISCV_PMU_SBI` install stub unavailable extensions; `kvm_vcpu_sbi_find_ext()` matches SBI extid ranges while `riscv_vcpu_get_sbi_ext()` maps KVM extension indices. Study the distinction between extid range matching and `ext_status[]` index state, the v0.1 `a1` return special case, and that multi-enable/disable helpers ignore per-extension errors while `get_multi` depends on caller-zeroed `reg_val`.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_base.c`
- Purpose and integration: implements SBI Base extension queries for spec version, implementation identity/version, extension probing, and vendor/arch/impl IDs. This is the mandatory anchor extension in `vcpu_sbi.c`.
- Key symbols/config/deps/risks: `kvm_sbi_ext_base_handler()` uses guest args `a6/a0` and calls `kvm_vcpu_sbi_find_ext()` for `SBI_EXT_BASE_PROBE_EXT`. Experimental/vendor probe requests are intentionally forwarded to userspace, so study how kernel-only probing differs from delegated probing.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_forward.c`
- Purpose and integration: declares pure forwarding-only SBI extension descriptors for experimental, vendor, debug console (`DBCN`), and proxy/multiplex (`MPXY`) IDs. No per-extension logic exists here beyond range/default policy.
- Key symbols/config/deps/risks: all handlers point to `kvm_riscv_vcpu_sbi_forward_handler`; `DBCN` and `MPXY` are `default_disabled`. The file matters as registry data: enablement policy lives here, real behavior lives in userspace.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_fwft.c`
- Purpose and integration: implements SBI FWFT feature control plus KVM state-register plumbing for feature enable/lock/value state. It allocates per-vCPU FWFT configs in `init`, resets feature hardware-facing state, and exposes `KVM_REG_RISCV_SBI_FWFT` registers.
- Key symbols/config/deps/risks: core abstractions are `struct kvm_sbi_fwft_feature`, `features[]`, `kvm_fwft_get_feature()`, and the per-feature callbacks for misaligned exception delegation and, on `!CONFIG_32BIT`, pointer masking PMLEN. Study the split between SBI runtime access and one-reg access (`one_reg_access` toggles immediate CSR writes), feature support probing via ISA/CSR behavior, and the subtle lock semantics where only `SBI_FWFT_SET_FLAG_LOCK` is accepted.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_hsm.c`
- Purpose and integration: implements SBI Hart State Management using KVM vCPU power-state primitives. It starts/stops target vCPUs, reports stopped/suspended/started state, and maps retentive suspend to `kvm_riscv_vcpu_wfi()`.
- Key symbols/config/deps/risks: `kvm_sbi_hsm_vcpu_start/stop/get_status()` use `mp_state_lock`, `kvm_get_vcpu_by_id()`, `__kvm_riscv_vcpu_power_on/off()`, and `kvm_riscv_vcpu_sbi_request_reset()`. Study lock coverage around target state transitions and the limited suspend support: non-retentive suspend is explicitly unsupported.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_pmu.c`
- Purpose and integration: dispatches SBI PMU calls into KVM PMU helpers for counter enumeration, configuration, start/stop, firmware counter reads, shared-memory snapshots, and event info. It is only active when the PMU backend has finished init.
- Key symbols/config/deps/risks: `kvm_sbi_ext_pmu_probe()` exposes `kvpmu->init_done`; handler builds 64-bit values from register pairs on `CONFIG_32BIT`. Study the contract that helper failures may return Linux errors to exit the ioctl loop, while some PMU operational failures are expected to be converted into SBI errors instead of forcing userspace exits.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_replace.c`
- Purpose and integration: implements in-kernel replacements for TIME, IPI, RFENCE, and SRST SBI extensions. These are the core low-level virtualization services most guests expect.
- Key symbols/config/deps/risks: time uses `kvm_riscv_vcpu_timer_next_event()`, IPI uses hart-mask iteration and soft interrupts, RFENCE maps guest fence requests onto host-side `hfence` helpers, and SRST exits with `KVM_EXIT_SYSTEM_EVENT`. Study hart-mask/base semantics carefully; `hbase == -1UL` is special, and RFENCE intentionally rejects nested-virtualization HFENCE variants.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_sta.c`
- Purpose and integration: implements SBI steal-time accounting and exposes state registers for the configured shared-memory GPA. Runtime updates happen through `kvm_riscv_vcpu_record_steal_time()`.
- Key symbols/config/deps/risks: `kvm_sbi_sta_steal_time_set_shmem()` validates 64-byte alignment, zeroes the guest structure with `kvm_vcpu_write_guest()`, and stores `current->sched_info.run_delay` deltas. Study the guest-memory access pattern in `record_steal_time()`; it assumes the 64-byte structure stays within one page and disables the feature on bad HVA translation.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_system.c`
- Purpose and integration: implements the suspend-to-RAM SBI extension path that mostly validates state, records reset resume parameters, then forwards the actual suspend operation to userspace.
- Key symbols/config/deps/risks: `kvm_sbi_ext_susp_handler()` checks suspend type, requires supervisor-origin (`SR_SPP`), validates the resume address HVA, and denies suspend unless all other vCPUs are stopped. It is `default_disabled`, so study both enablement and the userspace dependency.

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_v01.c`
- Purpose and integration: implements legacy SBI v0.1 calls spanning console, timer, IPI, shutdown, and remote fences. It keeps compatibility for older guests when `CONFIG_RISCV_SBI_V01` is enabled.
- Key symbols/config/deps/risks: console calls are forwarded; timer/IPI/fence/shutdown are handled in kernel; hart masks can be read indirectly from guest memory through `kvm_riscv_vcpu_unpriv_read()`. Study the legacy calling convention split (`a7` selects extension/function directly) and the trap-redirection path via `retdata->utrap`.

## `sources/bpf-next/arch/riscv/kvm/vcpu_switch.S`
- Purpose and integration: assembly context-switch path between host and guest, plus a nested-acceleration entry path and an unprivileged-trap helper. It is the ABI-critical save/restore bridge for GPRs/CSRs and optional FPU state.
- Key symbols/config/deps/risks: macros like `SAVE_HOST_GPRS`, `SAVE_GUEST_GPRS`, and CSR swaps around `SSTATUS/STVEC/SEPC/SSCRATCH` encode the exact vCPU context layout from `asm-offsets.h`; `__kvm_riscv_nacl_switch_to` injects SBI IDs into `a6/a7` before `ecall`. Study register/CSR ordering carefully; any offset drift or incomplete save set is fatal.

## `sources/bpf-next/arch/riscv/kvm/vcpu_timer.c`
- Purpose and integration: per-vCPU virtual timer backend used by SBI time emulation and timer register access. It supports either host `VSTIMECMP`/SSTC-backed delivery or hrtimer-based emulation.
- Key symbols/config/deps/risks: core paths are `kvm_riscv_delta_cycles2ns()`, hrtimer expiry callbacks, `kvm_riscv_vcpu_timer_{restore,sync,save}`, and `kvm_riscv_vcpu_{get,set}_reg_timer()`. Study the backend-selection logic around `kvm_riscv_isa_check_host(SSTC)` and the `set_reg_timer()` state case: enabling the timer passes `reg_val` to `timer_next_event()` rather than `t->next_cycles`, which is suspicious and worth verifying.

## `sources/bpf-next/arch/riscv/kvm/vcpu_vector.c`
- Purpose and integration: manages guest/host vector context reset/save/restore and exposes vector CSRs/registers through `KVM_ONE_REG`. It only compiles vector save/restore support under `CONFIG_RISCV_ISA_V`.
- Key symbols/config/deps/risks: vector enablement is tracked in guest `sstatus` (`SR_VS_*`), vector data storage is dynamically allocated in `kvm_riscv_vcpu_alloc_vector_context()`, and register addressing is centralized in `kvm_riscv_vcpu_vreg_addr()`. Study the `vlenb` invariants and the separation between compile-time vector support and per-vCPU ISA availability.

## `sources/bpf-next/arch/riscv/kvm/vm.c`
- Purpose and integration: VM-level RISC-V KVM hooks for creation/destruction, IRQ routing, capability queries, and GPA-bits reconfiguration. It ties MMU, AIA interrupt controller, and guest timer setup into VM lifecycle.
- Key symbols/config/deps/risks: `kvm_arch_init_vm()` allocates guest stage page tables, initializes VMID state, AIA, and guest timer; `kvm_vm_ioctl_enable_cap()` handles `KVM_CAP_RISCV_MP_STATE_RESET` and `KVM_CAP_VM_GPA_BITS`. Study the lock ordering comment (`kvm->lock -> kvm->slots_lock`) and the restriction that GPA-bits changes require no vCPUs and empty memslots.

## `sources/bpf-next/arch/riscv/kvm/vmid.c`
- Purpose and integration: allocates and rolls guest-stage VMIDs, including global versioning and whole-system guest TLB invalidation on rollover. It is the VMID side of guest-stage address-space tagging.
- Key symbols/config/deps/risks: globals `vmid_version`, `vmid_next`, `vmid_bits`, and `vmid_lock` coordinate allocation; `kvm_riscv_gstage_vmid_detect()` probes hardware by writing `HGATP`. Study the rollover path in `kvm_riscv_gstage_vmid_update()`: once VMIDs exhaust, all online CPUs receive global guest TLB flushes and all vCPUs get `KVM_REQ_UPDATE_HGATP`.

## `sources/bpf-next/arch/riscv/lib/Makefile`
- Purpose and integration: build manifest for generic RISC-V lib routines, with feature-gated string, vector-usercopy, cache-block-zero, and 64-bit helper objects.
- Key symbols/config/deps/risks: `CONFIG_MMU`, `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_ZICBOZ`, `CONFIG_64BIT`, and KASAN configs decide which optimized implementations are built. Study it alongside the assembly/C helpers to know which fast paths are even reachable in a given kernel.

## `sources/bpf-next/arch/riscv/lib/clear_page.S`
- Purpose and integration: optimized `clear_page()` using `Zicboz` cache-block zero instructions when available, with fallback to `__memset`.
- Key symbols/config/deps/risks: `CBOZ_ALT` uses the alternatives framework and `riscv_cboz_block_size`; the loop is specialized for block sizes up to 4 KiB. Study the block-size assumptions and fallback jump targets, since this is performance- and correctness-sensitive low-level memory code.

## `sources/bpf-next/arch/riscv/lib/csum.c`
- Purpose and integration: checksum helpers, notably a 64-bit `csum_ipv6_magic()` and fast `do_csum()` paths with alignment-aware and no-alignment variants.
- Key symbols/config/deps/risks: uses `riscv_has_extension_likely(RISCV_ISA_EXT_ZBB)` and toolchain gates for ZBB folding sequences, plus KASAN explicit read checks. Study the over-read-on-alignment design: it is intentional, but only safe because unused bytes are masked out.

## `sources/bpf-next/arch/riscv/lib/delay.c`
- Purpose and integration: spin-based delay primitives `__delay`, `udelay`, and `ndelay` derived from cycle counters and calibrated loop constants.
- Key symbols/config/deps/risks: `UDELAY_MULT`/`NDELAY_MULT` encode integer approximations of timebase math, with a slower large-delay fallback for `udelay()`. Study the assumptions called out in comments (`HZ` bounds, overflow reasoning) because these constants are architecture calibration policy.

## `sources/bpf-next/arch/riscv/lib/error-inject.c`
- Purpose and integration: tiny arch hook for function error injection, redirecting execution to the return address.
- Key symbols/config/deps/risks: `override_function_with_return()` calls `instruction_pointer_set(regs, regs->ra)` and is marked `NOKPROBE_SYMBOL`. ABI-wise it assumes standard RISC-V `ra` return linkage.

## `sources/bpf-next/arch/riscv/lib/memcpy.S`
- Purpose and integration: optimized `memcpy` with small-copy byte path, aligned bulk register-copy path, and tail handling.
- Key symbols/config/deps/risks: it requires matching low-order alignment between src/dst for the large word-copy path and unrolls 16 register-width transfers per iteration. Study the overlap assumption: this is plain `memcpy`, not overlap-safe.

## `sources/bpf-next/arch/riscv/lib/memmove.S`
- Purpose and integration: overlap-safe `memmove` supporting forward/reverse byte copy, co-aligned bulk copy, and misaligned fixup copy.
- Key symbols/config/deps/risks: the implementation is heavily structured around `SZREG` alignment and reverse/forward pointer pairs; comments explicitly note it currently assumes little-endian for misaligned fixup loops. Endianness is the main study risk here.

## `sources/bpf-next/arch/riscv/lib/memset.S`
- Purpose and integration: optimized `memset` using alignment fixup plus a large Duff’s-device-style unrolled store loop.
- Key symbols/config/deps/risks: it broadcasts the byte value across XLEN and then writes 32 `REG_S` slots per iteration. Study the control-flow assumption that instruction lengths are 32-bit for the computed jump into the unrolled body.

## `sources/bpf-next/arch/riscv/lib/riscv_v_helpers.c`
- Purpose and integration: C-side vector usercopy orchestrator used by `uaccess.S` fast paths when vector support and policy allow it.
- Key symbols/config/deps/risks: `enter_vector_usercopy()` checks `may_use_simd()`, brackets vector assembly helpers with `kernel_vector_begin/end()`, and falls back to scalar helpers on residual bytes or disallowed SIMD use. Study the `enable_sum` naming versus called helper choice; the branch reads counterintuitively and is worth cross-checking with the assembly entry points.

## `sources/bpf-next/arch/riscv/lib/strchr.S`
- Purpose and integration: simple bytewise `strchr` implementation exported as the generic symbol.
- Key symbols/config/deps/risks: masks `c` to 8 bits, walks until match or NUL, and returns `0` on failure. No ZBB fast path here, so it is correctness-oriented rather than aggressively optimized.

## `sources/bpf-next/arch/riscv/lib/strcmp.S`
- Purpose and integration: `strcmp` with baseline bytewise path plus an alternatives-selected ZBB optimized implementation.
- Key symbols/config/deps/risks: `__ALTERNATIVE_CFG` patches in `strcmp_zbb` only when config and hardware/toolchain support align. Study the aligned-word ZBB loop: it uses `orc.b` null detection and branchless sign synthesis rather than returning raw byte differences.

## `sources/bpf-next/arch/riscv/lib/strlen.S`
- Purpose and integration: `strlen` with bytewise fallback and ZBB optimized scanning.
- Key symbols/config/deps/risks: ZBB path uses `orc.b` plus `ctz/clz` depending on endianness to find the first NUL within a word. Study the first-word alignment handling because it shifts away irrelevant prefix bytes rather than pre-copying them.

## `sources/bpf-next/arch/riscv/lib/strncmp.S`
- Purpose and integration: bounded string compare with baseline byte loop and ZBB optimized aligned-word path.
- Key symbols/config/deps/risks: fast path limits the aligned scan using `t4 = a0 + a2` and `t6 = aligned end`; fallback path handles both mismatch and count exhaustion. Study how count limiting interacts with whole-word comparisons before dropping to byte mode.

## `sources/bpf-next/arch/riscv/lib/strnlen.S`
- Purpose and integration: bounded string length with bytewise and ZBB optimized implementations.
- Key symbols/config/deps/risks: ZBB path mirrors `strlen` but caps the result with `minu(..., maxlen)` and explicitly handles `maxlen == 0`. Study the first-chunk accounting and limit clamping, since both early NUL and maxlen exhaustion are valid exits.

## `sources/bpf-next/arch/riscv/lib/strrchr.S`
- Purpose and integration: simple bytewise `strrchr` that keeps the last seen matching pointer while scanning to NUL.
- Key symbols/config/deps/risks: returns the final match or `0`; `c` is masked to 8 bits. The implementation is straightforward but ABI-visible through `EXPORT_SYMBOL`.

## `sources/bpf-next/arch/riscv/lib/tishift.S`
- Purpose and integration: 128-bit shift helper routines `__lshrti3`, `__ashrti3`, and `__ashlti3` for 64-bit builds needing compiler runtime support.
- Key symbols/config/deps/risks: these routines treat `(a1:a0)` as a two-word integer and special-case shifts crossing the 64-bit midpoint. Study sign-extension behavior in `__ashrti3` and the word-split ABI if tracing compiler-generated callers.

## `sources/bpf-next/arch/riscv/lib/uaccess.S`
- Purpose and integration: main usercopy and `clear_user` assembly routines, including vector-dispatch trampolines and scalar fault-tolerant copies with exception-table fixups.
- Key symbols/config/deps/risks: `fixup` wraps loads/stores with `_asm_extable`; scalar copy has aligned word-copy and shift-copy modes; `SR_SUM` is toggled around accesses. Study the return convention carefully: on fault these routines return uncopied byte count, not errno.

## `sources/bpf-next/arch/riscv/lib/uaccess_vector.S`
- Purpose and integration: vectorized usercopy inner loops used by the C helper and assembly trampolines when vector usercopy is enabled.
- Key symbols/config/deps/risks: `vsetvli` chooses byte elements with `m8`, `vle8.v`/`vse8.v` are exception-wrapped, and the store-fault fixup consults `CSR_VSTART` to compute residual bytes. This file is ABI-relevant because partial-progress accounting must match scalar fallback expectations.

## `sources/bpf-next/arch/riscv/mm/Makefile`
- Purpose and integration: build manifest for RISC-V MMU/memory-management sources, with special CFLAGS for early init code and config-gated object lists.
- Key symbols/config/deps/risks: `init.o` is forced to `-mcmodel=medany`, optionally `-fno-pie`, and excludes ftrace/KASAN instrumentation where early boot constraints require it. Study this with `init.c`: the build flags are part of correctness, not just optimization.

## `sources/bpf-next/arch/riscv/mm/cache-ops.c`
- Purpose and integration: registration point for non-standard noncoherent cache-maintenance callbacks.
- Key symbols/config/deps/risks: `noncoherent_cache_ops` is a global `__ro_after_init` struct filled by `riscv_noncoherent_register_cache_ops()`. It is tiny but critical glue for SoC-specific cache ops used later in DMA sync paths.

## `sources/bpf-next/arch/riscv/mm/cacheflush.c`
- Purpose and integration: instruction-cache flush policy, CBO block-size discovery, and userspace icache-flush context controls. It handles both SMP shootdowns and deferred per-mm stale-mask flushing.
- Key symbols/config/deps/risks: `flush_icache_mm()` uses `mm->context.icache_stale_mask`, SBI remote fence or IPIs, and per-thread/per-process policy flags via `riscv_set_icache_flush_ctx()`. Study the memory-ordering comments and the DT/ACPI block-size discovery; both are architecture contract points.

## `sources/bpf-next/arch/riscv/mm/context.c`
- Purpose and integration: MMU context switching and ASID allocation for process address spaces, plus deferred icache-flush handling during `switch_mm`.
- Key symbols/config/deps/risks: `use_asid_allocator` gates the advanced path; `current_version`, `context_asid_map`, per-CPU `active_context/reserved_context`, and rollover flushing implement generational ASIDs. Study the race-handling comments in `set_mm_asid()` and the fact that no-ASID mode relies on full local TLB flushes.

## `sources/bpf-next/arch/riscv/mm/dma-noncoherent.c`
- Purpose and integration: DMA cache-maintenance backend for non-coherent devices, using standard CMOs or registered non-standard ops.
- Key symbols/config/deps/risks: `arch_sync_dma_for_device/cpu()`, `arch_dma_prep_coherent()`, and `arch_setup_dma_ops()` are the main interfaces; `riscv_cbom_block_size` and `noncoherent_cache_ops` select implementation. Study the warning/taint behavior: the code explicitly flags platforms whose cache-block size or lack of ops make DMA correctness out-of-spec.

## `sources/bpf-next/arch/riscv/mm/extable.c`
- Purpose and integration: architecture exception-table fixup handlers for generic fixups, uaccess error+zeroing, and unaligned-load zero-padding.
- Key symbols/config/deps/risks: `fixup_exception()` dispatches on `ex->type`; register access is encoded by offsets in `ex->data`. Study `ex_handler_load_unaligned_zeropad()`: it reconstructs data by aligned host load plus shift, so the exception metadata contract must stay exact.

## `sources/bpf-next/arch/riscv/mm/fault.c`
- Purpose and integration: main page-fault handler, covering kernel/user faults, vmalloc synchronization faults, VMA locking, retries, signals, and fatal kernel fault reporting.
- Key symbols/config/deps/risks: `handle_page_fault()` coordinates `lock_vma_under_rcu()`/`lock_mm_and_find_vma()`, `handle_mm_fault()`, `fixup_exception()`, and `do_trap()`. Study the special kernel-uaccess-without-`SR_SUM` check and the vmalloc fault path: both are architecture-specific and easy to miss in higher-level MM reading.

## `sources/bpf-next/arch/riscv/mm/hugetlbpage.c`
- Purpose and integration: hugetlb and Svnapot huge-mapping support, including allocation/lookup, NAPOT-aware clear/set/update flows, and hugepage-size validation/init.
- Key symbols/config/deps/risks: under `CONFIG_RISCV_ISA_SVNAPOT`, helpers like `huge_ptep_get()`, `set_huge_pte_at()`, and `huge_ptep_set_access_flags()` must treat a NAPOT mapping as multiple coordinated PTEs with break-before-make semantics. Study the flush-heavy update rules; they are there to satisfy privileged-spec invalidation requirements.

## `sources/bpf-next/arch/riscv/mm/init.c`
- Purpose and integration: core early/late memory-management bring-up, including bootmem reservation, SATP mode selection, page-table creation, fixmap/trampoline setup, linear mapping, KASLR relocation support, crashkernel reservation, memory hotplug helpers, and execmem ranges.
- Key symbols/config/deps/risks: `setup_vm()`, `setup_vm_final()`, `create_pgd_mapping()` family, `kernel_map`, `satp_mode`, and `pt_ops` are the key orchestration pieces. Study the staged boot model carefully: MMU-off early mapping, fixmap-assisted page-table construction, then final swap to `swapper_pg_dir`; many invariants are enforced only by comments and `BUG_ON`s.

## `sources/bpf-next/arch/riscv/mm/kasan_init.c`
- Purpose and integration: early and final KASAN shadow mapping setup for RISC-V, including temporary early shadow, shallow vmalloc shadow population, and transition from early to final page tables.
- Key symbols/config/deps/risks: `kasan_early_populate_*`, `kasan_populate_*`, `create_tmp_mapping()`, `kasan_early_init()`, and `kasan_init()` manipulate page tables directly using `pt_ops` and memblock allocations. Study the page-table-level special casing for sv39/sv48/sv57 and the temporary mapping swap; this is boot-critical and architecture-specific.

## `sources/bpf-next/arch/riscv/mm/pageattr.c`
- Purpose and integration: kernel page-permission modification helpers behind `set_memory_*`, including huge-mapping splitting for 64-bit linear aliases.
- Key symbols/config/deps/risks: `__set_memory()` walks kernel page tables with `pageattr_ops`, and on 64-bit may split p4d/pud/pmd huge mappings so kernel and linear aliases can be updated consistently. Study the alias update logic: vmalloc/module mappings require per-page linear-alias updates, and flush strategy differs between 32-bit and 64-bit.

## `sources/bpf-next/arch/riscv/mm/pgtable.c`
- Purpose and integration: small but central pgtable helpers for access-flag updates, p4d/pud folding behavior, huge-vmap helpers, THP invalidation, and shadow-stack-aware write permission helpers.
- Key symbols/config/deps/risks: `ptep_set_access_flags()` has a special path for `SVVPTC`; `pud_offset()` and `p4d_offset()` depend on runtime page-table-level enablement; huge-vmap helpers convert between leaf and table forms. Study the flush semantics comments, especially THP collapse and non-leaf-to-leaf transitions.
