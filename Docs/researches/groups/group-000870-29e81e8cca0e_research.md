## `sources/bpf-next/arch/s390/kernel/smp.c`
- Core s390 SMP implementation: CPU discovery, boot/secondary startup, stop/restart signaling, lowcore allocation, hotplug, emergency stop, and sysfs control for CPU configure/rescan.
- Key state is per-CPU `struct pcpu` in `pcpu_devices`; logical CPU IDs are translated to physical CPU addresses only here. Important globals: `smp_cpu_mtid`, `smp_cpu_mt_shift`, `ipl_pcpu`, `cpu_setup_mask`, `smp_cpu_state_mutex`.
- SIGP helpers (`__pcpu_sigp_relax`, `pcpu_sigp_retry`, `pcpu_stopped`, `pcpu_running`) are the hardware control path. External-call bits (`ec_*`) drive reschedule, stop, call-function, machine-check, and irq_work delivery via `smp_handle_ext_call()`.
- Startup path is `smp_detect_cpus()` -> `smp_prepare_cpus()`/`smp_prepare_boot_cpu()` -> `__cpu_up()` -> `pcpu_alloc_lowcore()`/`pcpu_prepare_secondary()`/`pcpu_start_fn()` -> `smp_start_secondary()`. Hot-unplug path is `__cpu_disable()`/`__cpu_die()`/`cpu_die()`.
- Integrates with SCLP topology/core discovery, lowcore/abs-lowcore handling, scheduler IPIs, crash dump save areas, sysfs CPU attributes, and topology updates.
- Risks/study notes: lowcore lifetime and prefix switching are delicate; many loops busy-wait on SIGP or status bits; several paths assume strict ordering under `smp_cpu_state_mutex` and CPU hotplug locks; SMT handling affects logical numbering and must stay consistent with topology and crash-dump code.

## `sources/bpf-next/arch/s390/kernel/stackprotector.c`
- Patches compiled stack-protector references so the guard comes from lowcore stack canary storage instead of a fixed `__stack_chk_guard` address.
- Central routine `__stack_protector_apply()` walks a linker-generated table (`__stack_protector_loc` entries from the kernel linker script) and rewrites `LARL/LGRL` RIL instructions into `LLILF` with `__LC_STACK_CANARY` or `LOWCORE_ALT_ADDRESS` offset.
- `vaddress_to_insn()`/`insn_to_vaddress()` abstract decompressor-vs-runtime address translation; `stack_protector_verify()` enforces expected opcode forms before patching.
- Decompressor support (`__DECOMPRESSOR`, `__stack_protector_apply_early()`) lets early boot patch the image before DAT is enabled.
- Dependencies: `s390_kernel_write()`, lowcore relocation state, linker-provided `vmlinux.stack_prot_start/end`.
- Risks/study notes: correctness depends on compiler emitting only the expected RIL instruction shapes; unexpected opcodes panic in decompressor mode; this is ABI/tooling-sensitive because it rewrites machine code in-place.

## `sources/bpf-next/arch/s390/kernel/stacktrace.c`
- Provides kernel and user stack walking for s390, including reliable kernel traces and user-mode unwinding with VDSO-frame handling.
- `arch_stack_walk()` iterates frames through the generic s390 unwinder; `arch_stack_walk_reliable()` rejects non-task stacks, pt_regs-based frames, missing return addresses, unwind errors, and rethook trampolines.
- `arch_stack_walk_user_common()` manually follows user backchains and handles the special VDSO wrapper frame layout via `stack_frame_vdso_wrapper`.
- Depends on `asm/unwind.h`, `current->mm->context.asce_limit`, `vdso_text_size()`, and perf callchain helpers.
- Integration role: backend for stacktrace consumers, perf callchains, and any generic kernel facility asking the arch to walk stacks.
- Risks/study notes: user unwinding is intentionally conservative and can stop on invalid SP/IP alignment or inaccessible memory; VDSO wrapper knowledge must match `vdso_user_wrapper.S`.

## `sources/bpf-next/arch/s390/kernel/sthyi.c`
- Emulates or forwards the STHYI instruction, exposing hypervisor/LPAR CPU capacity and identity data to the kernel and userspace syscall `s390_sthyi`.
- Data model is packed output sections `hdr_sctn`, `mac_sctn`, `par_sctn`; output is cached for 1 second in `sthyi_cache` under `sthyi_mutex` because backing hypervisor calls are expensive.
- Information sources are `stsi()`, `diag204()` extended CPU/partition data, and `diag224()` CPU-type/name mapping; `fill_diag()` derives shared/dedicated CP/IFL counts, caps, group caps, weights, and flags.
- `fill_dst()` prefers real STHYI when facility 74 exists; otherwise it synthesizes the page-sized result and preserves cached data on `-EBUSY`.
- Integration role: exported `sthyi_fill()` API plus `SYSCALL_DEFINE4(s390_sthyi)` userspace interface.
- Risks/study notes: packed wire-format structures are ABI-sensitive; validity bits are crucial because partial source failures are represented in-band; cache reuse on busy conditions means callers may receive stale but intentionally retained data.

## `sources/bpf-next/arch/s390/kernel/syscall.c`
- Defines the s390 syscall dispatch table and a few non-generic syscall entry points with s390-specific ABI quirks.
- `sys_call_table` is generated from `asm/syscall_table.h`; wrappers include `s390_ipc` (5-argument demux variant), `s390_personality`, and `ni_syscall`.
- `__do_syscall()` is the real user->kernel syscall entry path: copies old PSW/int-code from lowcore, updates timers, enables IRQs, decodes syscall number from SVC immediate or `%gpr1`, handles restart_syscall PC rewind, runs ptrace/seccomp/etc via `syscall_enter_from_user_mode_work()`, then dispatches through `sys_call_table`.
- The ptrace ABI conflict around `gpr2` is handled with `PIF_SYSCALL_RET_SET`; if set, the syscall is skipped after entry work.
- Dependencies: lowcore fields, generic entry-common helpers, `array_index_nospec`, and generated syscall headers.
- Risks/study notes: syscall-number sourcing from either instruction immediate or register is s390-specific; restart handling uses `restart_block.arch_data` semantics that are easy to misread.

## `sources/bpf-next/arch/s390/kernel/syscalls/Makefile`
- Kbuild rules for generating s390 syscall UAPI and internal headers from `syscall.tbl`.
- Produces `arch/.../include/generated/uapi/asm/unistd_64.h` via `scripts/syscallhdr.sh` and `arch/.../include/generated/asm/syscall_table.h` via `scripts/syscalltbl.sh`.
- `common,$*` ABI selection matches the table format in this arch, and `targets` ensures generated files are tracked for incremental builds.
- Integration role: feeds `syscall.c` and exported UAPI numbers.
- Risks/study notes: generated-header workflow is part of the syscall ABI surface; changes in `syscall.tbl` or scripts alter both kernel dispatch and userspace numbering.

## `sources/bpf-next/arch/s390/kernel/syscalls/syscall.tbl`
- Canonical s390 syscall-number table; defines syscall number, ABI (`common` only here), public name, and kernel entry symbol.
- Includes s390-specific entries such as `s390_ipc`, `s390_personality`, `s390_runtime_instr`, `s390_guarded_storage`, `s390_sthyi`, and PCI MMIO helpers, alongside generic Linux syscalls.
- `sys_ni_syscall` placeholders preserve numbering for removed/unsupported legacy interfaces.
- Integration role: source for generated `unistd_64.h` and `syscall_table.h`; effectively the syscall ABI contract for s390 userspace.
- Risks/study notes: numbering stability matters; adding or repurposing entries is ABI-sensitive. Study alongside `syscall.c` and the generator Makefile.

## `sources/bpf-next/arch/s390/kernel/sysinfo.c`
- Exposes machine, LPAR, VM, and topology information through `/proc/sysinfo`, debugfs STSI raw pages, and a service-level registration/printing interface.
- `stsi_1_1_1`, `stsi_1_2_2`, `stsi_2_2_2`, `stsi_3_2_2`, `stsi_15_1_x` decode different STSI levels, convert EBCDIC/UTF-8 names, and print fields with special handling for historical STSI quirks.
- Service-level subsystem keeps a global list under `service_level_sem`; `/proc/service_levels` sequences registered providers, with a built-in VM provider using `cpcmd("QUERY CPLEVEL")`.
- `s390_adjust_jiffies()` recalculates `loops_per_jiffy` from STSI CPU capability using kernel FPU helpers because capability encoding can be floating-point-like.
- Debugfs uses `STSI_FILE()` macros to expose raw STSI blocks by level and a symlink to the active topology level.
- Risks/study notes: many fields are firmware-defined and encoding-sensitive; capability handling is intentionally odd; proc/debugfs output depends on STSI availability and topology feature flags.

## `sources/bpf-next/arch/s390/kernel/text_amode31.S`
- Holds helper code/data that must remain below 2 GiB so 31-bit addressing mode instructions and low-address firmware interactions remain valid after relocation.
- Provides AMODE31 wrappers for DIAG instructions (`_diag14_amode31`, `_diag210_amode31`, `_diag8c_amode31`, `_diag26c_amode31`, `_diag0c_amode31`) with `sam31`/`sam64` transitions and AMODE31 exception tables.
- `_diag308_reset_amode31` is the most involved path: saves control regs/FPC/prefix/PSW, sets restart PSW at absolute 0, issues DIAG 308 reset, switches back to ESAME, restores state, and resumes.
- `BR_EX_AMODE31_r14` is a local return thunk because normal expoline thunks might be unreachable from below-2G text.
- Integration role: linked into `.amode31.*` regions described in `vmlinux.lds.S`; used by code needing 31-bit-safe firmware calls.
- Risks/study notes: highly ABI/hardware-sensitive assembly; relocation, prefix, and mode-switch details must match linker placement and exception-table format exactly.

## `sources/bpf-next/arch/s390/kernel/time.c`
- Implements s390 TOD-clock clocksource/clockevent setup plus STP (Server Time Protocol) synchronization, persistent clock reads, and STP sysfs exposure.
- Early init reads PTFF capabilities (`ptff_function_mask`), LPAR offset, and initial leap seconds. Main clocksource is `clocksource_tod`; per-CPU clockevent device is the clock comparator in lowcore.
- `get_phys_clock()` returns external-epoch physical time if sync state is valid; sync validity is tracked per CPU via `clock_sync_word` and global flags.
- STP flow: `stp_reset()` probes control support, `stp_work_fn()` programs/queries STP, `stp_sync_clock()` stop-machines CPUs to apply a synchronized delta, `clock_sync_global/local()` update TOD base, comparator values, and VDSO data.
- Exposes STP state via a dedicated `stp` bus with sysfs attributes like `ctn_id`, `timing_mode`, `leap_seconds`, and writable `online`.
- Risks/study notes: synchronization correctness depends on stop-machine sequencing and per-CPU sync bits; sysfs reads are guarded by `stp_mutex`; several error states deliberately map to `-EAGAIN`/`-EACCES`/`-EOPNOTSUPP` instead of silent fallback.

## `sources/bpf-next/arch/s390/kernel/topology.c`
- Manages CPU topology discovery, masks, polarization/dispatching mode, and scheduler-domain rebuild triggers for s390 hardware topology.
- Internal linked lists of `mask_info` represent drawers/books/sockets; `cpu_topology[]` stores per-CPU IDs and masks used by generic scheduler topology hooks.
- `tl_to_masks()` parses STSI level 15 topology entries into mask lists; `update_cpu_masks()` derives thread/core/book/drawer/package masks and hiperdispatch state from `cpu_setup_mask`, SMT settings, and topology mode.
- Topology mode can be hardware, single, or package emulation; early param `topology=` and sysctl `/proc/sys/s390/topology` switch behavior. `dispatching` sysfs and `polarization` sysctl drive PTF horizontal/vertical dispatch management.
- Integration role: called from SMP bringup/hotplug and topology rescan paths; also updates `CIF_DEDICATED_CPU` flags on all CPUs.
- Risks/study notes: many updates depend on `smp_cpu_state_mutex` plus scheduler rebuild timing; STSI parsing must match firmware layout; topology polling timer is heuristic and intentionally racy.

## `sources/bpf-next/arch/s390/kernel/trace.c`
- Minimal tracepoint plumbing for diagnose instruction tracing.
- Defines `CREATE_TRACE_POINTS` for `asm/trace/diag.h`, exports `s390_diagnose`, and provides `trace_s390_diagnose_norecursion()` with per-CPU depth tracking to avoid recursive trace emission.
- Lockdep is explicitly skipped because tracing under lockdep recursion would be unsafe.
- Integration role: low-level DIAG instrumentation hook for other s390 code paths.
- Risks/study notes: intentionally tiny but very sensitive to recursion/IRQ state; only safe because it saves/restores local IRQ state and uses per-CPU depth.

## `sources/bpf-next/arch/s390/kernel/traps.c`
- Main s390 program-check and trap handling implementation for user and kernel faults, including illegal ops, FP/vector exceptions, monitor events, PER traps, and guest-fault short-circuiting.
- `do_report_trap()`/`do_trap()` centralize signal-vs-kernel-die behavior; `get_trap_ip()` reconstructs the faulting user address from PSW/int-code or transactional trap data.
- `illegal_op()` distinguishes breakpoints, uprobes, and genuine SIGILL; `data_exception()` and `vector_exception()` decode FPC-derived causes; `monitor_event_exception()` integrates BUG/WARN infrastructure.
- `__do_pgm_check()` copies lowcore fault state into `pt_regs`, handles guest-fault handoff to KVM, updates timers on user entry, processes PER, enables IRQ state, and dispatches through `pgm_check_table[128]`.
- `trap_init()` enables machine-check bits in lowcore new-PSWs and validates monitor-call support.
- Risks/study notes: trap code is tightly coupled to entry.S/lowcore layout; PER and guest-fault paths are special cases worth studying first; `pgm_check_table` is the authoritative mapping from program-interruption code to handler.

## `sources/bpf-next/arch/s390/kernel/unwind_bc.c`
- Backchain-based unwinder for s390 kernel stacks; supplies the arch unwind primitives used by stack walking.
- `__unwind_start()` initializes unwind state from pt_regs, current frame, or saved kernel SP, validates stack membership via `get_stack_info()`, and optionally skips to a requested first frame.
- `unwind_next_frame()` handles three cases: current pt_regs frame, ordinary backchain frame, or pt_regs found at a stack bottom. It updates `state->sp`, `state->ip`, `state->regs`, `state->reliable`, and error/stop conditions.
- `unwind_get_return_address()` only returns kernel text addresses; final user-mode pt_regs or corruption ends the walk.
- Integration role: backend for `stacktrace.c` and any consumer using s390 unwind APIs.
- Risks/study notes: reliability depends on ABI-compliant backchains and correct stack classification; code is marked `__no_kmsan_checks` because walking uninitialized frames is expected.

## `sources/bpf-next/arch/s390/kernel/uprobes.c`
- s390 uprobe/uretprobe backend, including XOL setup/teardown, PER interaction, notifier hooks, and emulation of PC-relative long instructions that cannot execute correctly from the XOL area.
- `arch_uprobe_pre_xol()` rejects 24/31-bit modes, saves PER/int-code state, redirects PSW to `xol_vaddr`, and enables single-step; `arch_uprobe_post_xol()` restores state and applies fixups for PSW-relative and branch cases.
- `arch_uprobe_exception_notify()` intercepts `DIE_BPT` and `DIE_SSTEP` for uprobe pre/post single-step notifiers.
- The emulation block centers on `handle_insn_ril()`, which decodes a subset of RIL loads/stores/compares and uses `get_user`/`put_user` plus `sim_stor_event()` to preserve PER semantics.
- Integration role: ties trap handling, single-step control-register updates, and generic uprobes together for s390 user processes.
- Risks/study notes: 24/31-bit modes are explicitly unsupported here; emulation only covers specific RIL opcodes; trap synthesis writes `regs->int_code` and reuses generic trap reporting paths.

## `sources/bpf-next/arch/s390/kernel/uv.c`
- Common Ultravisor support for protected virtualization hosts/guests, including init, page state transitions, sysfs exposure, and secret-store helpers.
- Boot-preserved exports `prot_virt_guest`, `prot_virt_host`, and `uv_info` bridge boot code and runtime. `setup_uv()` reserves base storage and invokes `UVC_CMD_INIT_UV` on PV hosts.
- Page-state helpers include `uv_pin_shared()`, `uv_destroy[_folio/_pte]()`, `uv_convert_from_secure[_folio/_pte]()`, `__make_folio_secure()`, and `arch_make_folio_accessible()`. `PG_arch_1` is the local hint that a small folio may be secure/shared-sensitive.
- `s390_wiggle_split_folio()` is a helper for callers that need a small folio before secure conversion, handling writeback-triggered retries.
- Sysfs under `firmware/uv` exposes query metadata, installed key hashes, and PV host/guest booleans. Secret APIs include `uv_find_secret()` and `uv_retrieve_secret()`.
- Risks/study notes: firmware return codes are normalized into Linux errno values in many places; folio refcount freezing and writeback avoidance are central to correctness; sysfs availability depends on UV facility/call support bits.

## `sources/bpf-next/arch/s390/kernel/vdso.c`
- Runtime setup for the s390 vDSO mapping and page list.
- `map_vdso()` installs VVAR first with `vdso_install_vvar_mapping()`, then the text image as a sealed special mapping; `vdso_mremap()` keeps `mm->context.vdso_base` updated.
- `vdso_addr()` randomizes placement below `VDSO_BASE` when ASLR is enabled. `arch_setup_additional_pages()` is the exec-time entry point.
- `vdso_getcpu_init()` writes the CPU number into the TOD programmable field early so vDSO `getcpu` can be lockless.
- `vdso_apply_alternatives()` applies alternative instruction patches inside the built vDSO ELF before exposing it; `vdso_setup_pages()` turns the embedded blob into a page list.
- Risks/study notes: mapping order and lengths must match the linker script and `VDSO_NR_PAGES`; alternative patching means the vDSO is post-processed machine code, not just linked bytes.

## `sources/bpf-next/arch/s390/kernel/vdso/Makefile`
- Builds the s390 vDSO shared object, stripped image, wrapper object, and generated offset header.
- Splits assembly objects (`obj-vdso`) from C objects (`obj-cvdso`), strips profiling/expoline flags, forces PIC, disables stack protector, and uses `lib/vdso/Makefile.include` checks.
- Links `vdso.so.dbg` with `vdso.lds`, then strips to `vdso.so`; `vdso_wrapper.o` `incbin`s the final blob into the kernel image. `include/generated/vdso-offsets.h` is generated from `nm` output via `gen_vdso_offsets.sh`.
- Integration role: produces the binary consumed by `vdso_wrapper.S` and runtime `vdso.c`.
- Risks/study notes: build flags are ABI-relevant; removing tracing/stack-protector flags is intentional for tiny, self-contained userspace code.

## `sources/bpf-next/arch/s390/kernel/vdso/gen_vdso_offsets.sh`
- Tiny helper script that turns `nm` output for `__kernel_*` vDSO symbols into `#define vdso_offset_*` constants.
- Uses a `sed` regexp to emit symbol offsets in sorted, deterministic form.
- Integration role: feeds `include/generated/vdso-offsets.h`, likely for kernel-side consumers needing offsets inside the vDSO blob.
- Risks/study notes: symbol-name convention is the contract; script simplicity means renaming exported vDSO symbols changes generated macros directly.

## `sources/bpf-next/arch/s390/kernel/vdso/getcpu.c`
- vDSO implementation of `getcpu` for s390.
- Reads the TOD clock extended format and returns `clk.pf` as the current CPU number; NUMA node is always reported as zero here.
- Depends on the kernel having programmed the TOD programmable field via `vdso_getcpu_init()`.
- Integration role: called through the userspace wrapper symbol `__kernel_getcpu`.
- Risks/study notes: correctness depends on the programmable field being updated on CPU startup/migration paths.

## `sources/bpf-next/arch/s390/kernel/vdso/note.S`
- Emits ELF note metadata into the vDSO PT_NOTE segment.
- Currently writes a Linux version-code note using the generic `ELFNOTE_*` macros.
- Integration role: included by the vDSO linker script in `.note.*`.
- Risks/study notes: small but ABI-visible to userspace tooling that inspects vDSO notes.

## `sources/bpf-next/arch/s390/kernel/vdso/vdso.h`
- Local header declaring s390 vDSO entry points: `getcpu`, `gettimeofday`, `clock_gettime`, `clock_getres`, and `__kernel_getrandom`.
- Pulls in `vdso/datapage.h` for shared vDSO data definitions.
- Integration role: shared declarations for vDSO C sources.
- Risks/study notes: function signatures are userspace ABI surface inside the built DSO.

## `sources/bpf-next/arch/s390/kernel/vdso/vdso.lds.S`
- Linker script for the s390 vDSO ELF shared object.
- Defines one RX PT_LOAD text segment plus note/dynamic/eh-frame headers, exports only `__kernel_*` API symbols under `VDSO_VERSION_STRING`, and discards writable sections.
- Places `.altinstructions`/`.altinstr_replacement` inside the text image so runtime alternative patching can operate on the vDSO.
- Includes VVAR symbols via `VDSO_VVAR_SYMS` and aligns/exports `_end`/`etext` as usual.
- Risks/study notes: linker script is central to vDSO ABI/layout; exported symbols and program-header layout must match runtime mapping and userspace expectations.

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_generic.c`
- Thin wrappers around generic lib/vDSO gettimeofday/clock APIs.
- Includes `lib/vdso/gettimeofday.c` directly and exposes the s390-named entry points that the assembly wrapper exports.
- Integration role: architecture glue between generic clock code and s390 symbol naming.
- Risks/study notes: behavior mostly lives in the included generic file, so local logic is minimal.

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_user_wrapper.S`
- Userspace-facing vDSO wrappers that provide ABI-compatible entry stubs.
- `vdso_func` macro creates wrappers for `gettimeofday`, `clock_getres`, `clock_gettime`, and `getcpu` that allocate a VDSO stack frame, save `%r14`, zero the backchain, call `__s390_vdso_*`, then restore and return.
- Separate `vdso_syscall` stubs expose `restart_syscall`, `sigreturn`, and `rt_sigreturn` by issuing `svc` directly.
- Motivation is explicit: older glibc versions called vDSO functions without allocating a stack frame, so the wrapper normalizes the frame layout.
- Risks/study notes: stack layout here must stay in sync with user stack unwinding logic in `stacktrace.c`.

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_wrapper.S`
- Embeds the built `vdso.so` binary into the kernel image using `.incbin`.
- Defines page-aligned `vdso_start`/`vdso_end` symbols in data.
- Integration role: runtime `vdso.c` maps pages from this embedded blob.
- Risks/study notes: build dependency in the Makefile is necessary because `incbin` is opaque to normal dependency tracking.

## `sources/bpf-next/arch/s390/kernel/vdso/vgetrandom-chacha.S`
- Vectorized ChaCha20 block generator used by the s390 vDSO getrandom path.
- `__arch_chacha20_blocks_nostack` generates N 64-byte blocks using vector registers only, with alternative sequences depending on facility 148 for endianness conversion/storage strategy.
- Inputs are destination pointer, key, counter pointer, and block count; nonce is fixed to zero in this helper. Counter is incremented and written back.
- Clears sensitive vector state before return, including an early-exit alternative when temp registers were unused.
- Integration role: architecture-specific fast PRNG primitive for `__cvdso_getrandom`.
- Risks/study notes: pure assembly crypto is highly ABI/hardware-sensitive; facility-conditional alternatives and endian handling are the main study points.

## `sources/bpf-next/arch/s390/kernel/vdso/vgetrandom.c`
- s390 vDSO `getrandom` front-end.
- Uses `__cvdso_getrandom()` when facility 129 exists; otherwise falls back to the real syscall via `getrandom_syscall()`.
- Contains the standard opaque-state probe case returning `-ENOSYS` when asked only about support.
- Integration role: exported as `__kernel_getrandom` through the linker script and wrapper layer.
- Risks/study notes: fast path availability is hardware-dependent; fallback behavior intentionally preserves generic vDSO probing semantics.

## `sources/bpf-next/arch/s390/kernel/vmcore_info.c`
- Adds s390-specific data to vmcoreinfo for crash dump consumers.
- Publishes symbols and values such as `lowcore_ptr`, `high_memory`, `SAMODE31`, `EAMODE31`, identity base, KASLR offsets, and writes the vmcoreinfo note physical address into absolute lowcore.
- Integration role: used during crash dump setup so makedumpfile/crash tools can interpret s390 memory layout.
- Risks/study notes: values are tooling-facing ABI; absolute lowcore write is architecture-specific and required for dump readers.

## `sources/bpf-next/arch/s390/kernel/vmlinux.lds.S`
- Main s390 kernel linker script controlling section layout, bootdata preservation, AMODE31 placement, alternative tables, stack protector tables, and final image metadata.
- Defines separate text/data PT_LOADs, custom handling for `.data..ro_after_init`, `.amode31.*`, `.stack_prot_table`, `.nospec_*`, and emits `.vmlinux.info` used by the decompressor.
- Explicitly asserts `.got.plt`, `.plt`, and `.rela.*` are empty or reserved-only, which enforces no runtime PLT/RELA in the kernel image.
- Includes boot-data preservation macros, per-CPU layout, init/freeable sections, and KASAN/stackprotector conditional metadata.
- Integration role: fundamental build artifact tying together many files in this manifest, especially stack protector patching and AMODE31 helpers.
- Risks/study notes: linker-defined symbols are consumed directly by runtime code; layout changes can silently break boot, decompressor patching, or crash tooling.

## `sources/bpf-next/arch/s390/kernel/vtime.c`
- Implements virtual CPU timer accounting, steal-time accounting, MT scaling, and a per-CPU virtual timer list layered on the CPU timer.
- `do_account_vtime()` reads lowcore timer/clock deltas, updates user/system/guest/hardirq/softirq timers, computes steal time, and accounts scaled times for SMT utilization.
- Timer API consists of `init_virt_timer`, `add_virt_timer[_periodic]`, `mod_virt_timer[_periodic]`, and `del_virt_timer`; expiration is driven by `virt_timer_expire()` over a sorted global list.
- `vtime_task_switch()` and `vtime_flush()` move lowcore timing state between tasks and flush pending accounting, including steal time.
- Integration role: ties entry/exit timing, scheduler accounting, and virtual timer interrupts together; `vtime_init()` is called during CPU timer setup.
- Risks/study notes: shared timer list plus per-CPU accounting is subtle; SMT scaling math comes from `stcctm()` snapshots and deserves separate study if utilization numbers matter.

## `sources/bpf-next/arch/s390/kernel/wti.c`
- Support for warning track interruption (WTI), where a high-priority per-CPU thread acknowledges hypervisor warning-track events and temporarily suppresses I/O interrupts.
- Per-CPU `wti_state` holds debug data, pending flag, and the RT worker thread. External interrupt handler `wti_interrupt()` disables I/O interrupts, records current PID/IP, marks pending, and wakes the thread.
- The smpboot thread calls `diag49c(DIAG49C_SUBC_ACK)` to yield/acknowledge; failures are logged into s390dbf and counted.
- Exposes stats via debugfs `wti/stat` and raw debug events via `wti_dbg`.
- Integration role: enabled only when `sclp.has_wti`; registered late with its own IRQ subclass and debugfs.
- Risks/study notes: interrupt masking only touches CR6 I/O bits, not all interrupts; behavior is hypervisor-specific and timing-sensitive.

## `sources/bpf-next/arch/s390/kvm/Kconfig`
- Kconfig entry point for s390 KVM support.
- `VIRTUALIZATION` is default-on; `KVM` defaults to built/available and selects a large set of common KVM capabilities plus s390-relevant async PF, VFIO, irqchip, and MMU aging support.
- `KVM_S390_UCONTROL` adds userspace-controlled VM mode behind `CAP_SYS_ADMIN`.
- Integration role: gates build of `arch/s390/kvm`.
- Risks/study notes: config selects indicate what common KVM subsystems s390 depends on; UCONTROL is the notable s390-specific feature knob here.

## `sources/bpf-next/arch/s390/kvm/Makefile`
- Build file for s390 KVM objects.
- Pulls in generic `virt/kvm/Makefile.kvm`, adds include paths for `virt/kvm` and `arch/s390/kvm`, and defines `kvm-y` object list.
- Core objects include `kvm-s390`, intercept/interrupt/priv/sigp/diag/gaccess/guestdbg/vsie/pv/dat/gmap/faultin`; PCI support is conditional on `CONFIG_VFIO_PCI_ZDEV_KVM`.
- Integration role: ties arch KVM implementation into the kernel build under `CONFIG_KVM`.
- Risks/study notes: object list shows subsystem boundaries; `dat.o` from this manifest is one part of a larger KVM MMU stack.

## `sources/bpf-next/arch/s390/kvm/dat.c`
- s390 KVM guest-address-space mapping engine: allocates and walks guest DAT tables, manages large-page splitting, hole/token entries, storage keys/PGSTEs, CMMA state, prefix notifications, and age/reference tracking.
- Memory-cache helpers (`kvm_s390_mmu_cache_topup`, `dat_alloc_*`) avoid allocation under hot paths. `dat_set_asce_limit()` grows/shrinks guest ASCE levels by wrapping/unwrapping CRST tables.
- `dat_entry_walk()` is the central walker: navigates ASCE->CRST->PMD->PTE with flags controlling hole handling, allocation, splitting, leaf return, and skey usage. `_dat_walk_gfn_range()` generalizes range walks with callback ops.
- Update paths use atomic CRSTE/PMD exchange helpers (`dat_crstep_xchg_atomic`, `dat_ptep_xchg`) to avoid invalid intermediate states, especially around prefix areas and storage-key preservation.
- Higher-level services include storage-key get/set/reset, slot/token insertion, PT value access, young-bit testing, prefix-notification setting, ESSA/CMMA state operations, and CMMA import/export.
- Risks/study notes: this file is concurrency- and ABI-heavy. Key study points are PGSTE locking, large-page split semantics, hole/token encoding, and which functions require `kvm->mmu_lock` or extra folio/page references.
