## `sources/bpf-next/arch/powerpc/include/asm/plpar_wrappers.h`
Purpose: thin inline wrapper layer over pSeries PAPR hypervisor calls (`plpar_hcall*`) for MMU, VPA, TCE, guest, HTM, and partition-mode operations.

Important symbols/configuration: gated by `CONFIG_PPC_PSERIES`; key helpers include `plpar_pte_*`, `plpar_tce_*`, `plpar_set_mode()`, guest lifecycle helpers (`plpar_guest_create*`, `*_get_state`, `*_run_vcpu`, `*_delete`), and `pseries_rpt_invalidate()`. Non-pSeries builds get stubbed zero-return helpers for a subset of APIs.

Dependencies: relies on `<asm/hvcall.h>` constants like `H_*`, return-buffer sizes `PLPAR_HCALL_BUFSIZE`/`PLPAR_HCALL9_BUFSIZE`, and scheduler/delay helpers (`cond_resched`, `cpu_relax`, `msleep`, `mdelay`).

Integration role: centralizes retry policy for `H_BUSY`/`H_IS_LONG_BUSY` and extracts return values from hypervisor return buffers so callers can use typed C helpers rather than raw hcalls.

Risks: retry behavior differs by call site (`cond_resched`, spin with `cpu_relax`, `mdelay`, or `msleep`), so latency/context assumptions matter; several helpers write output parameters unconditionally after hcall return; `pseries_rpt_invalidate()` escalates to full flush then `BUG()` on persistent failure.

Study notes: watch the distinction between normal and `_raw` variants for real-mode use; `cede_processor()` deliberately uses a non-traced hcall in RCU idle context; guest-state APIs surface failing element index only for specific hypervisor validation errors.

## `sources/bpf-next/arch/powerpc/include/asm/plpks.h`
Purpose: public interface and constants for the pSeries Platform Keystore (PLPKS).

Important symbols/configuration: enabled by `CONFIG_PSERIES_PLPKS`; defines policy flags (`PLPKS_IMMUTABLE`, `PLPKS_SIGNEDUPDATE`, etc.), algorithm flags (`PLPKS_ALG_RSA2048/4096`), size limits, timeouts, and data structures `plpks_var`, `plpks_var_name`, `plpks_var_name_list`.

Dependencies: Linux basic types/list/kobject headers; callers interact through declared APIs for read/write/remove, signed update, FDT population, sysfs softlink creation, and wrapping-key operations.

Integration role: exposes the keystore capability surface to platform, firmware-variable, and config-export code without embedding implementation details here.

Risks: fallback stubs are asymmetric: some functions return harmless defaults, others invoke `BUILD_BUG()`, so misuse in disabled configurations is intentionally compile-breaking rather than runtime-safe.

Study notes: ownership and OS metadata are explicit fields rather than inferred; maximum data/name sizes are fixed here, which likely shape userspace-visible limits elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/pmac_feature.h`
Purpose: PowerMac platform feature-control API plus machine-type taxonomy and low-level macio/uninorth access helpers.

Important symbols/configuration: `pmac_call_feature()` dispatches via `ppc_md.feature_call` only on `powermac`; many `PMAC_FTR_*` selectors define control points for SCC, IDE, USB, FireWire, sleep, GPIO, MPIC, etc. The header also enumerates many motherboard type IDs and flags.

Dependencies: uses `ppc_md` machine descriptor, Open Firmware `device_node`, `macio_bus`, PCI types, and raw MMIO helpers (`in_le32`, `out_be32`, etc.).

Integration role: provides the stable selector namespace and data structures that PowerMac platform code and legacy drivers use to toggle board-specific hardware functions.

Risks: header explicitly notes implementations may eventually block; `PMAC_FTR_DEF(x)` is defined after many selector macros but only as macro text substitution, so include-order inside the file is okay but easy to misread; duplicated numeric model IDs exist (`PMAC_TYPE_TITANIUM4` and `PMAC_TYPE_EMAC` both `0x50`), implying IDs are not globally unique across families.

Study notes: `macio_chip` and `uninorth_*` portions are arch-internal, not general driver API; endian differences are encoded in separate `MACIO_*` vs `UN_*` accessor families.

## `sources/bpf-next/arch/powerpc/include/asm/pmac_low_i2c.h`
Purpose: low-level PowerMac I2C bus abstraction for platform code and legacy controller drivers.

Important symbols/configuration: enumerates I2C modes (`dumb`, `std`, `stdsub`, `combined`), address direction bits, bus types (`keywest`, `pmu`, `smu`), and bus feature flags (`pmac_i2c_can_largesub`, `pmac_i2c_multibus`).

Dependencies: opaque `pmac_i2c_bus`, `device_node`, and standard `i2c_adapter`; all real behavior lives in out-of-line implementations declared here.

Integration role: bridges OF device nodes and controller instances, exposes adapter matching helpers for driver discovery, and provides platform-only transaction primitives (`open`, `close`, `setmode`, `xfer`).

Risks: comments indicate legacy locking APIs remain exported for `i2c-keywest`; consumers must respect bus/node semantics for multibus controllers because address extraction strips encoded bus bits.

Study notes: `pmac_i2c_get_dev_addr()` returns the 7-bit address already shifted for direct OR with `pmac_i2c_read`/`write`, which is a subtle API contract.

## `sources/bpf-next/arch/powerpc/include/asm/pmac_pfunc.h`
Purpose: framework API for Apple PowerMac “platform functions”, including parsed command blobs, driver handler registration, execution, and interrupt clients.

Important symbols/configuration: `pmf_handlers` is the core interpreter vtable with GPIO/register/I2C/config-space/delay/mask-compare hooks; `pmf_function` stores parsed function metadata, flags, and refcount; `pmf_irq_client` represents interrupt subscribers.

Dependencies: Linux lists, modules, kref, device tree nodes, and per-driver handler implementations.

Integration role: decouples platform-function bytecode parsing/execution from device-specific primitives; drivers register handlers once, and callers invoke functions by name/target/flags through `pmf_do_functions()` or `pmf_call_function()`.

Risks: typo in macro name `PMF_FLGAS_ON_TERM` looks accidental but is ABI-visible in source; callback rules are strict, especially IRQ client handlers being invoked under spinlock and forbidden from re-entering PMF APIs.

Study notes: `PMF_FLAGS_ON_DEMAND` is central to high-level calls; pointer arguments conventionally point to `u32`, which is easy to violate if a caller assumes native word-size pointers.

## `sources/bpf-next/arch/powerpc/include/asm/pmc.h`
Purpose: interface for reserving and controlling PMC/perf interrupt hardware on PowerPC.

Important symbols/configuration: global `perf_irq` callback, reservation helpers `reserve_pmc_hardware()`/`release_pmc_hardware()`, and `ppc_enable_pmcs()`. On `CONFIG_PPC_BOOK3S_64`, `ppc_set_pmu_inuse()` updates per-CPU/per-LPAR state.

Dependencies: `pt_regs`, `lppaca`, `firmware_has_feature(FW_FEATURE_LPAR)`, and `paca` accessors.

Integration role: coordinates exclusive PMU ownership between perf and platform virtualization state, informing firmware/hypervisor-visible per-CPU bookkeeping.

Risks: `ppc_set_pmu_inuse()` has split behavior depending on LPAR and HV KVM configs; non-64-bit builds silently compile to no-op, so callers must not expect observable state everywhere.

Study notes: there are two state locations on some builds: `lppaca()->pmcregs_in_use` for pSeries LPAR visibility and `paca()->pmcregs_in_use` for HV/KVM.

## `sources/bpf-next/arch/powerpc/include/asm/pnv-ocxl.h`
Purpose: PowerNV/OpenCAPI/OCXL platform API for PCI device setup, translation control, SPA management, and TLB invalidation.

Important symbols/configuration: defines transport-layer template/rate constants, ATSD register offsets and bitfields (`PNV_OCXL_ATSD_LNCH_*`, `AVA`, `STAT`), and prototypes for actag/PASID/TL configuration and LPAR mapping.

Dependencies: Linux PCI core and bitfield macros; implementations are elsewhere.

Integration role: gives OCXL drivers a platform-specific contract for programming PowerNV facilities that generic PCI APIs do not cover.

Risks: many interfaces pass raw MMIO mappings or physical addresses (`rate_buf_phys`, `arva`) and expect exact sizes; ATSD bit definitions are low-level and easy to misuse if field packing is wrong.

Study notes: `pnv_ocxl_tlb_invalidate()` likely depends on the `map_lpar()`-returned ARVA window; `PNV_OCXL_ATSD_TIMEOUT` suggests synchronous invalidation waits are bounded.

## `sources/bpf-next/arch/powerpc/include/asm/pnv-pci.h`
Purpose: PowerNV PCI hotplug and OPAL PCI utility declarations.

Important symbols/configuration: slot-ID encoding macros (`PCI_SLOT_ID`, `PCI_PHB_SLOT_ID`), OPAL presence/power accessors, MSI EOI helper, and the central `struct pnv_php_slot` state machine.

Dependencies: Linux PCI/hotplug/IRQ/device-tree types and `opal-api.h`.

Integration role: supports PCI slot discovery, power control, dynamic DT updates, and hotplug slot object lifetime in PowerNV systems.

Risks: `pnv_php_slot` owns both firmware/device-tree buffers and workqueue/state fields, indicating nontrivial lifecycle; callers must respect `state` transitions and kref-managed ownership.

Study notes: `PNV_PHP_FLAG_BROKEN_PDC` signals platform quirks at slot level; hotplug code tracks both logical bus/device objects and firmware DT fragments via `of_changeset`.

## `sources/bpf-next/arch/powerpc/include/asm/powernv.h`
Purpose: small PowerNV-only hook header.

Important symbols/configuration: gated by `CONFIG_PPC_POWERNV`; exports `powernv_set_nmmu_ptcr()`, `pnv_program_cpu_hotplug_lpcr()`, and `pnv_tm_init()`, with no-op stubs when disabled.

Dependencies: PowerNV platform code and callers needing NMMU/TM/hotplug setup.

Integration role: keeps call sites simple by providing build-time stubs for non-PowerNV builds.

Risks: only two functions get stubs; `pnv_program_cpu_hotplug_lpcr()` has no disabled-build declaration, so it must only be referenced under matching config elsewhere.

Study notes: `set_nmmu_ptcr` ties directly to nested MMU support hinted elsewhere in `prom.h` option vectors.

## `sources/bpf-next/arch/powerpc/include/asm/ppc-opcode.h`
Purpose: master catalog of PowerPC register numbers, immediate helpers, opcode fields, raw instruction encodings, and `.long` emission macros for instructions assemblers may not know.

Important symbols/configuration: register aliases (`__REG_*`, `_R*`), immediate extraction helpers (`IMM_*`, `PPC_HA`, etc.), opcode constants (`OP_*`, `OP_19_XOP_*`, `OP_31_XOP_*`), raw builders (`PPC_RAW_*`), and assembly-string wrappers (`PPC_*`).

Dependencies: `asm-const.h`; extensively reused by inline asm, probe logic, code patching, and assembly headers.

Integration role: provides a single source of truth for instruction encodings used by generated code, emulation/decoding, barriers, low-level runtime patching, and compatibility with older toolchains.

Risks: macro density is very high; some raw macros appear typo-prone or inconsistent at a glance, e.g. `PPC_RAW_ERATSX(t, a, w)` references `b` rather than `w`, and `PPC_ERATRE` passes `(a, a, w)` into the raw macro. Those may be latent bugs or unused paths.

Study notes: distinguish numeric opcode constants from full 32-bit instruction words; prefixed-instruction support is present (`PPC_PREFIX_*`, `PPC_RAW_PLXVP_*`), so this header spans old and newer ISA generations.

## `sources/bpf-next/arch/powerpc/include/asm/ppc-pci.h`
Purpose: common PowerPC PCI arch declarations, especially PHB/device-tree/RTAS/EEH integration.

Important symbols/configuration: available only with `CONFIG_PCI`; exports global PHB/device handles, BUID helpers, device-node traversal, RTAS config-space accessors, IOMMU registration hooks, and EEH helper prototypes under `CONFIG_EEH`.

Dependencies: Linux PCI plus `asm/pci-bridge.h`; optional ties to RTAS, IOMMU API, EEH, and FSL ULI support.

Integration role: central header joining generic PCI enumeration with PowerPC-specific firmware, PHB, and error-recovery infrastructure.

Risks: no-op stubs appear for some disabled configurations, so behavior can collapse silently outside matching config sets; consumers of EEH APIs must guard on `CONFIG_EEH`.

Study notes: `PCI_BUSNO(bdfn)` is a simple extractor macro, while more complex PHB/firmware interactions stay out-of-line.

## `sources/bpf-next/arch/powerpc/include/asm/ppc4xx.h`
Purpose: minimal PPC4xx platform declaration.

Important symbols/configuration: single prototype `ppc4xx_reset_system(char *cmd)` marked `__noreturn`.

Dependencies: platform reset implementation elsewhere.

Integration role: exposes the architecture-specific reset entrypoint to callers needing hard reset on 4xx systems.

Risks: none visible beyond the strong non-return contract.

Study notes: this header is intentionally tiny compared with broader platform headers, suggesting reset is its only shared interface here.

## `sources/bpf-next/arch/powerpc/include/asm/ppc_asm.h`
Purpose: large assembly support header for PowerPC kernel/low-level code, covering register save/restore macros, stack frame conventions, symbol declaration helpers, address loading, fixups, and assorted ISA/platform quirks.

Important symbols/configuration: `SAVE_GPRS`/`REST_GPRS`, FP/VR/VSR save macros, `SANITIZE_*` macros for interrupt register clearing, `_GLOBAL`/`_GLOBAL_TOC`, `LOAD_REG_*`, `PPC_CREATE_STACK_FRAME`, `MFTB/MFTBL`, `TLBSYNC`, `FIXUP_ENDIAN`, and register name aliases (`r0`..`r31`, `vs0`..`vs63`, etc.).

Dependencies: includes processor, firmware, feature-fixup, extable, and opcode headers; many paths split on `__powerpc64__`, ABI version, endianness, BookE/Book3S, sanitization, kprobes, and CPU errata configs.

Integration role: foundational macro layer used by most PowerPC assembly sources for portable stack layout, symbol ABI correctness, CPU-feature patching, and exception entry/exit mechanics.

Risks: correctness is highly config-sensitive; wrong macro choice can break ABI, TOC setup, endianness switching, or context save format. There is at least one typo in comments (“incdentially”), but more importantly some macros clobber LR or assume specific register availability.

Study notes: `FIXUP_ENDIAN` is a notable trampoline pattern using a endian-misread instruction stream; `SOFT_MASK_TABLE`/`RESTART_TABLE` emit linker-visible metadata sections from C/asm stringified contexts.

## `sources/bpf-next/arch/powerpc/include/asm/preempt.h`
Purpose: PowerPC arch wrapper around generic preemption helpers, specializing IRQ-exit preemption decision.

Important symbols/configuration: `need_irq_preemption()` uses a `static_key` under `CONFIG_PREEMPT_DYNAMIC`, otherwise folds to `IS_ENABLED(CONFIG_PREEMPTION)`.

Dependencies: `asm-generic/preempt.h`, jump labels when dynamic preemption is enabled.

Integration role: lets IRQ exit paths query a cheap, architecture-local predicate that can be patched dynamically.

Risks: semantic difference between compile-time and runtime preemption modes means callers should treat this as the sole source of truth instead of duplicating config checks.

Study notes: this header is intentionally minimal but performance-sensitive because it sits in hot entry/exit paths.

## `sources/bpf-next/arch/powerpc/include/asm/probes.h`
Purpose: shared helpers for probe/kprobe style instrumentation on PowerPC.

Important symbols/configuration: `BREAKPOINT_INSTRUCTION` is `PPC_RAW_TRAP()`, trap-detection macros (`IS_TW`, `IS_TD`, `IS_TDI`, `IS_TWI`), `is_trap()`, `MSR_SINGLESTEP`, `can_single_step()`, and `enable_single_step()`.

Dependencies: disassembler helpers `get_op()`/`get_xop()`, opcode constants from `ppc-opcode.h`, and register/MSR/SPRN definitions.

Integration role: classifies instructions unsafe for software single-step emulation and programs per-task return MSR/debug registers for stepping across probes.

Risks: `can_single_step()` is whitelist-by-exclusion on opcode families, so newly introduced control-flow/system instructions could be missed; advanced debug register mode also masks `MSR_CE`, affecting exception behavior.

Study notes: on PPC64, both immediate and register-form trap instructions are treated as non-single-step-safe; BookE advanced debug uses `DBCR0_IC|DBCR0_IDM`.

## `sources/bpf-next/arch/powerpc/include/asm/processor.h`
Purpose: core CPU/thread-state definition header for PowerPC, covering per-thread architectural state, register-file save areas, task start/setup helpers, idle hooks, and miscellaneous arch utilities.

Important symbols/configuration: FP/VR state structs, `struct thread_struct`, `INIT_THREAD`, `TS_FPRWIDTH`/offset macros, `DEFAULT_PPR`, thread control fields for FPU/Altivec/VSX/SPE/TM/PMU/DEXCR, and helpers like `prefetch()`, `prefetchw()`, `spin_begin()/spin_cpu_relax()/spin_end()`.

Dependencies: VDSO processor defs, `reg.h`, `thread_info`, `ptrace`, hw breakpoint APIs, and many config-conditional platform headers.

Integration role: this is the central ABI between scheduler, signal/ptrace, exception entry, lazy register save/restore, transactional memory, and low-level CPU idle/spin behavior.

Risks: structure layout is highly config-fragmented and must remain in sync with assembly/context-switch code; fields like `regs`, checkpoint state, and lazy-load flags are subtle. `spin_*` behavior differs on ISA 3.1 via feature patching.

Study notes: `thread_struct` carries both live and checkpointed TM state; `NET_IP_ALIGN` is forced to `0` on PPC64 due to expensive unaligned DMA; `ARCH_MIN_TASKALIGN` is 16.

## `sources/bpf-next/arch/powerpc/include/asm/prom.h`
Purpose: Open Firmware / flattened device tree and PAPR capability definitions for PowerPC boot/platform code.

Important symbols/configuration: FDT token constants (`OF_DT_*`), `struct boot_param_header`, DMA-window parser, DRC info parser/state, and large sets of option-vector bits (`OV1_*` through `OV6_*`, especially `OV5_*` PAPR features).

Dependencies: firmware capability checks, OF `device_node`/`property`, big-endian types.

Integration role: describes the boot-time DT blob format passed from firmware/kexec and the negotiated architecture-capability vocabulary used with PAPR/Open Firmware.

Risks: comments reflect compatibility-sensitive firmware contracts; option-vector bit encodings are overloaded into `firmware_has_feature()` validation, so values are ABI-critical. Typo “retreival” is harmless but shows this is long-lived legacy surface.

Study notes: `OV5_*` encodings combine vector index and feature bits via `OV5_FEAT()`/`OV5_INDX()`; `MIN_RMA` establishes a hard minimum for CAS negotiation.

## `sources/bpf-next/arch/powerpc/include/asm/ps3.h`
Purpose: broad PS3 platform API exposing firmware versioning, OS area access, DMA/MMIO region management, interrupt wiring, LV1 result codes, system-bus device model, system manager hooks, and logical PMU support.

Important symbols/configuration: `union ps3_firmware_version`, `struct ps3_dma_region`/`ops`, `struct ps3_mmio_region`/`ops`, `enum lv1_result`, `struct ps3_system_bus_device`/`driver`, and many setup helpers (`ps3_dma_region_*`, `ps3_*irq_*`, `ps3_open_hv_device`, `ps3_lpm_*`).

Dependencies: Linux device model, completions/spinlocks/list handling, Cell PMU types, LV1 hypervisor APIs.

Integration role: central contract for PS3-specific drivers on the system bus, abstracting hypervisor-backed DMA, MMIO, interrupts, firmware storage, power control, and PMU access.

Risks: heavy reliance on platform-specific hypervisor semantics; many helpers return raw LV1 status codes; `ps3_result()` `BUG()`s on unknown codes in verbose builds, which is notable for debug robustness.

Study notes: system-bus devices unify disparate backends (SB, IOC0, VUART, LPM); preallocated buffers like `ps3fb_videomemory` and `ps3flash_bounce_buffer` are exported platform resources.

## `sources/bpf-next/arch/powerpc/include/asm/ps3av.h`
Purpose: protocol definitions for the PS3 AV backend command interface and higher-level AV mode-setting helpers.

Important symbols/configuration: extensive command IDs (`PS3AV_CID_*`), mode/port/color/audio constants, packet header structs (`ps3av_send_hdr`, `ps3av_reply_hdr`), command payload structs for monitor info, video/audio mode, mute, HDMI mode, and batched `ps3av_pkt_avb_param`.

Dependencies: PS3 transport layer implementation elsewhere; packet layout is ABI-sensitive and includes packed structures.

Integration role: defines the wire-format contract used by PS3 AV driver code to talk to backend firmware/system controller.

Risks: many fixed-width fields and packed layouts must match firmware exactly; `get_status(buf)` assumes a `u32`-indexed buffer layout; a mix of `u16`, `u32`, and bitfields makes host-endianness/layout review important.

Study notes: the header provides both low-level packet builders/senders (`ps3av_do_pkt`) and higher-level mode helpers (`ps3av_set_video_mode`, `ps3av_get_auto_mode`); `PS3AV_PKT_AVB_PARAM_MAX_BUF_SIZE` statically sizes a multiplexed payload area.

## `sources/bpf-next/arch/powerpc/include/asm/ps3gpu.h`
Purpose: small PS3 GPU LV1 helper layer for display sync/flip and framebuffer blit/setup operations.

Important symbols/configuration: LV1 GPU context attribute IDs (`L1GPU_CONTEXT_ATTRIBUTE_*`), sync constants, global `ps3_gpu_mutex`, and inline wrappers `lv1_gpu_display_sync()`, `lv1_gpu_display_flip()`, `lv1_gpu_fb_setup()`, `lv1_gpu_fb_blit()`, `lv1_gpu_fb_close()`.

Dependencies: mutex API and `lv1_gpu_context_attribute()` from `lv1call.h`.

Integration role: wraps repetitive LV1 context-attribute calls in typed helpers used by PS3 display/framebuffer code.

Risks: wrappers are thin and perform no validation; correctness depends entirely on passed context handle, offsets, and sizes.

Study notes: `L1GPU_FB_BLIT_WAIT_FOR_COMPLETION` is a high-bit flag on blit arguments, implying some callers can request synchronous completion behavior.

## `sources/bpf-next/arch/powerpc/include/asm/ps3stor.h`
Purpose: PS3 storage-device abstraction layered on top of the PS3 system bus and DMA facilities.

Important symbols/configuration: `struct ps3_storage_device` embeds `ps3_system_bus_device`, DMA region, IRQ/completion state, bounce buffer metadata, accessible region tracking, and a flexible array of `ps3_storage_region`.

Dependencies: Linux IRQ/completion support and `asm/ps3.h`.

Integration role: packages the common per-device state needed by PS3 disk/ROM/flash drivers and exposes setup/teardown plus raw command/sector I/O helpers.

Risks: flexible-array layout means allocation sizing must be exact; bounce-buffer fields suggest alignment/size constraints for DMA-capability gaps; command interfaces return raw `u64` LV1-like statuses rather than Linux errno.

Study notes: `accessible_regions` bitmask plus `region_idx` show region filtering is a first-class concern for storage access.

## `sources/bpf-next/arch/powerpc/include/asm/pte-walk.h`
Purpose: lockless kernel page-table walk helpers for PowerPC, including real-mode-safe virtual-to-physical translation in vmap space.

Important symbols/configuration: external `__find_linux_pte()`, wrappers `find_linux_pte()`, `find_init_mm_pte()`, and `ppc_find_vmap_phys()`.

Dependencies: `init_mm`, `pte_pfn()`, `PFN_PHYS()`, VM warning macros, and hugepage configuration.

Integration role: provides a common arch helper for code that must inspect kernel mappings without taking locks, especially in real mode or low-level contexts.

Risks: `find_linux_pte()` requires IRQs disabled and only warns if not; `ppc_find_vmap_phys()` assumes `init_mm` page tables are stable and do not use THP, except huge vmalloc/ioremap mappings.

Study notes: hugepage size is returned via `hshift`; on debug builds without hugepage configs, nonzero `hshift` is warned as impossible.

## `sources/bpf-next/arch/powerpc/include/asm/ptrace.h`
Purpose: PowerPC saved-register layout and core register-manipulation helpers for exceptions, syscalls, ptrace, and tracing.

Important symbols/configuration: `struct pt_regs`, stack-frame sizing macros, trap decoding (`TRAP`, `trap_is_syscall`, `trap_norestart`), return register setters, syscall success/value helpers, `current_pt_regs()`, and register/stack accessors for kprobes/tracing.

Dependencies: UAPI ptrace layout, `reg.h`, `paca`, thread flags, task stack helpers, and many config-conditioned fields (`KUAP`, `PKEY`, BookE MAS state).

Integration role: defines the canonical interrupt/syscall frame ABI between assembly entry code and C handlers, while providing safe helpers to mutate return state and inspect kernel arguments/registers.

Risks: struct layout must remain aligned and synchronized with assembly offsets; 32/64-bit and feature-conditioned trailing fields complicate any out-of-tree consumer assumptions. Trap word low bits are overloaded as flags, so raw `trap` is not the vector number.

Study notes: syscall return semantics differ for SCV vs classic syscall trap; `set_return_regs_changed()` invalidates cached SRR/HSRR state in `paca` on Book3S/64 when return state is modified.

## `sources/bpf-next/arch/powerpc/include/asm/qspinlock.h`
Purpose: PowerPC queued spinlock implementation front-end, including fast-path trylock/unlock and tuning knobs.

Important symbols/configuration: architecture tuning macros (`_Q_SPIN_EH_HINT`, `_Q_SPIN_TRY_LOCK_STEAL`, `_Q_SPIN_SPEC_BARRIER`, `_Q_SPIN_MISO*`), lock-state helpers, trylock implementations with/without stealing, `queued_spin_lock()`, and release-store unlock.

Dependencies: `arch_spinlock_t` layout from `qspinlock_types.h`, paravirt hooks, and PowerPC acquire/release semantics plus LL/SC instructions.

Integration role: supplies the arch-specific fast path and policy choices used by generic qspinlock infrastructure.

Risks: correctness depends on exact bitfield protocol in `lock->val`; trylock stealing deliberately bypasses strict FIFO fairness. Performance knobs are compile-time only, so unused paths may rot.

Study notes: owner CPU ID is encoded into the lock word on acquisition; PPC64 uses an `EH=1` reservation hint on LL/SC for acquisition-related accesses.

## `sources/bpf-next/arch/powerpc/include/asm/qspinlock_types.h`
Purpose: PowerPC-specific `arch_spinlock_t` layout and qspinlock bitfield definitions.

Important symbols/configuration: `struct qspinlock` with endian-dependent `locked` placement inside a 32-bit word, `_Q_*` offset/bit/mask definitions, and `__ARCH_SPIN_LOCK_UNLOCKED`.

Dependencies: Linux basic types and PowerPC byte order.

Integration role: defines the exact packed representation consumed by `qspinlock.h` fast paths and any generic queued-spinlock code that manipulates encoded owner/tail bits.

Risks: compile-time CPU-count limits are enforced with `#error`; bit allocations are architecture ABI for lock algorithms, so any change would ripple through asm/C fast paths.

Study notes: lock word contains more than a simple locked bit: owner CPU, “sleepy”, “must queue”, and tail CPU fields all live in the same 32-bit value.
