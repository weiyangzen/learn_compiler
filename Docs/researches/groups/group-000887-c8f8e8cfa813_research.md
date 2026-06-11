## `sources/bpf-next/arch/sparc/include/asm/vio.h`
Purpose: core SPARC VIO/LDC protocol header for sun4v virtual devices, defining on-wire message formats, ring descriptors, device/driver state, and the public VIO helper API. Important symbols: `vio_msg_tag` and its subtype enums, disk/net descriptor structs, `vio_dring_state`, `vio_dev`, `vio_driver`, `vio_driver_state`, handshake flags (`VIO_HS_*`), version helpers, and driver registration/probe/send prototypes; dependencies are Linux device/core types plus `asm/ldc.h` and `asm/mdesc.h`. Integration/risk/study: this is the ABI contract between VIO drivers and the LDC transport, so layout stability matters; ring helpers assume power-of-two sizing (`vio_dring_avail()` masks with `ring_size - 1`), several structs use flexible arrays, and the inline `void *` arithmetic relies on GNU C semantics.

## `sources/bpf-next/arch/sparc/include/asm/visasm.h`
Purpose: assembly/C helpers for entering VIS code while safely managing FPU state on SPARC64. Important symbols: `VISEntry`, `VISExit`, half/fast variants, `save_and_clear_fpu()`, and `vis_emul()`; dependencies are `asm/pstate.h`, `asm/ptrace.h`, and an external `VISenter` routine. Integration/risk/study: these macros are used by low-level VIS paths and depend on exact register clobber/preservation rules, especially `%o5` in the half-fast path; study `FPRS_FEF`/`FPRS_DU` handling first.

## `sources/bpf-next/arch/sparc/include/asm/vmalloc.h`
Purpose: placeholder arch header for vmalloc. Important symbols/config: none beyond the include guard. Integration/risk/study: it exists to satisfy include structure; there is no SPARC-specific vmalloc content here.

## `sources/bpf-next/arch/sparc/include/asm/winmacro.h`
Purpose: assembly macros for SPARC register window save/restore, trap-frame load/store, saved user-window handling, and current-task lookup. Important symbols: `STORE_WINDOW`, `LOAD_WINDOW`, `LOAD_PT_*`, `STORE_PT_*`, `SAVE_BOLIXED_USER_STACK`, and `LOAD_CURRENT`; dependencies are ptrace offset macros, `current_set`, and CPU-specific ASI/ASR access. Integration/risk/study: this is glue for trap/entry assembly, so offset correctness is critical; `LOAD_CURRENT` includes SMP patch-section machinery with platform-specific CPU-ID discovery.

## `sources/bpf-next/arch/sparc/include/uapi/asm/Kbuild`
Purpose: UAPI build rule declaring generated syscall-number headers. Important symbols/config: `generated-y += unistd_32.h` and `generated-y += unistd_64.h`. Integration/risk/study: user-visible syscall tables come from generated headers, so arch UAPI build correctness depends on this file.

## `sources/bpf-next/arch/sparc/include/uapi/asm/apc.h`
Purpose: UAPI for the APC power-management driver on older SPARC systems. Important symbols: APC ioctl numbers, register offsets, bit masks, and value enums for fan, convenience power, and bit ports; dependency is `linux/ioctl.h`. Integration/risk/study: user space and kernel driver must agree on these exact ioctl encodings and one-byte register semantics.

## `sources/bpf-next/arch/sparc/include/uapi/asm/asi.h`
Purpose: master list of SPARC ASI values across sun4c/sun4m/V8/V9/sun4v/LEON/Niagara-era CPUs. Important symbols: hundreds of `ASI_*` constants used by inline asm and trap code for MMU, cache, interrupt, physical, and diagnostic access. Integration/risk/study: this is core binary-tooling/ABI material for low-level code; many names alias the same numeric ASI for different CPUs, so validity is CPU-generation-specific.

## `sources/bpf-next/arch/sparc/include/uapi/asm/auxvec.h`
Purpose: SPARC-specific ELF auxiliary vector definitions. Important symbols: `AT_SYSINFO_EHDR`, ADI-related keys (`AT_ADI_BLKSZ`, `AT_ADI_NBITS`, `AT_ADI_UEONADI`), and `AT_VECTOR_SIZE_ARCH`. Integration/risk/study: these constants bridge kernel feature exposure to libc/runtime startup, especially for ADI-capable systems.

## `sources/bpf-next/arch/sparc/include/uapi/asm/bitsperlong.h`
Purpose: choose `__BITS_PER_LONG` for SPARC 32-bit vs 64-bit UAPI builds. Important symbols/config: compile-time branch on `__sparc__` and `__arch64__`, then include of `asm-generic/bitsperlong.h`. Integration/risk/study: small but ABI-critical; the include guard name still says `ALPHA`, which is cosmetic but worth noting.

## `sources/bpf-next/arch/sparc/include/uapi/asm/byteorder.h`
Purpose: declare SPARC UAPI byte order. Important symbols/config: inclusion of `linux/byteorder/big_endian.h`. Integration/risk/study: SPARC user ABI is modeled here as big-endian.

## `sources/bpf-next/arch/sparc/include/uapi/asm/display7seg.h`
Purpose: UAPI for Sun 7-segment display hardware. Important symbols: read/write/translate ioctls, flag bits (`D7S_POINT`, `D7S_ALARM`, `D7S_FLIP`), and symbolic glyph/segment values. Integration/risk/study: the interface is tiny but fully hardware-coded, so userspace must treat values as device-specific display encodings.

## `sources/bpf-next/arch/sparc/include/uapi/asm/envctrl.h`
Purpose: UAPI for UltraSPARC environment monitoring via `/dev/envctrl`. Important symbols: ioctl commands for temperatures/voltages/fans/global address plus status return enums; dependency is `linux/ioctl.h`. Integration/risk/study: comments document an ASCII-return protocol rather than typed binary results, which is unusual and easy for callers to mishandle.

## `sources/bpf-next/arch/sparc/include/uapi/asm/errno.h`
Purpose: SPARC errno numbering, matching SunOS where possible. Important symbols: SPARC-specific values from `EINPROGRESS` onward plus aliases like `EWOULDBLOCK`, `EFSBADCRC`, and `EFSCORRUPTED`. Integration/risk/study: userspace ABI depends on exact numbering, especially for compatibility with Sun-derived software.

## `sources/bpf-next/arch/sparc/include/uapi/asm/fbio.h`
Purpose: large Sun framebuffer compatibility UAPI. Important symbols: framebuffer type IDs, `fbtype`/`fbcmap`/`fbgattr`/cursor/WID/CLUT structs, many ioctls, and mmap offsets for cg14/leo devices. Integration/risk/study: this is a packed compatibility surface with `__user` pointers and legacy device-specific commands; structure layout and ioctl numbers are the main compatibility risk.

## `sources/bpf-next/arch/sparc/include/uapi/asm/fcntl.h`
Purpose: SPARC-specific open/fcntl flag definitions. Important symbols: arch values for `O_*`, `F_*`, `F_RDLCK`/`F_WRLCK`/`F_UNLCK`, and the `O_SYNC`/`O_DSYNC` compatibility scheme. Integration/risk/study: the `O_SYNC` comment explains a deliberate ABI trick; `O_NDELAY` differs between 32-bit and 64-bit builds.

## `sources/bpf-next/arch/sparc/include/uapi/asm/ioctl.h`
Purpose: SPARC ioctl bitfield encoding/decoding. Important symbols: `_IOC_*` bit widths/shifts/masks, constructors, and SPARC-specific decode helpers where DIR overlaps SIZE. Integration/risk/study: this encoding is ABI-defining for every SPARC ioctl; `_IOC_SIZE()` has custom logic because `_IOC_NONE` overlaps size bits.

## `sources/bpf-next/arch/sparc/include/uapi/asm/ioctls.h`
Purpose: SPARC tty/socket/file ioctl number definitions, including SunOS-compat names. Important symbols: `TC*`, `TIOC*`, `FIO*`, Linux serial ioctls, and packet-mode flags. Integration/risk/study: many values are hard-coded to preserve historical ABI; double-underscore names intentionally mark unsupported SunOS semantics.

## `sources/bpf-next/arch/sparc/include/uapi/asm/ipcbuf.h`
Purpose: define SPARC `ipc64_perm` layout for SysV IPC. Important symbols: `struct ipc64_perm` with 32/64-bit padding choices. Integration/risk/study: the extra padding is explicitly for kernel/userspace exchange stability.

## `sources/bpf-next/arch/sparc/include/uapi/asm/mman.h`
Purpose: SPARC mmap/mprotect UAPI additions over `mman-common.h`. Important symbols: `PROT_ADI`, SunOS-style map flags, and `MCL_*` values including `MCL_ONFAULT`. Integration/risk/study: `PROT_ADI` is the key arch-specific feature here; the rest are ABI flags with SunOS naming/history.

## `sources/bpf-next/arch/sparc/include/uapi/asm/msgbuf.h`
Purpose: SPARC `msqid64_ds` userspace layout. Important symbols: 32-bit/64-bit time field split handling and queue metadata fields. Integration/risk/study: another IPC structure where padding/time-width compatibility is the main concern.

## `sources/bpf-next/arch/sparc/include/uapi/asm/openpromio.h`
Purpose: UAPI for `/dev/openprom` and OpenPROM tree/property access. Important symbols: `openpromio`, `opiocdesc`, SunOS-compatible `OPROM*` ioctls, and BSD-style `OPIOC*` ioctls. Integration/risk/study: property payloads are variable-length/flexible-array based, and exact ioctl values matter for firmware tooling compatibility.

## `sources/bpf-next/arch/sparc/include/uapi/asm/oradax.h`
Purpose: Oracle DAX driver API for command submission/completion control blocks. Important symbols: `dax_command`, result structs/unions, mmap sizing constants, and `DAX_SUBMIT_*`/`DAX_CCB_*` enums. Integration/risk/study: comments say several enums must match hypervisor definitions, so drift would break userspace/kernel/HV interoperability.

## `sources/bpf-next/arch/sparc/include/uapi/asm/param.h`
Purpose: set SPARC executable page size before importing generic parameters. Important symbols/config: `EXEC_PAGESIZE 8192`. Integration/risk/study: this leaks directly into userspace ABI expectations.

## `sources/bpf-next/arch/sparc/include/uapi/asm/perfctr.h`
Purpose: obsolete SPARC performance-counter syscall API and event encodings. Important symbols: `enum perfctr_opcode`, privilege bits, Ultra-I/II/III PIC selector fields, and `vcounter_struct`. Integration/risk/study: the header explicitly says to use `perf_events` now; remaining content is historical ABI for old tooling.

## `sources/bpf-next/arch/sparc/include/uapi/asm/poll.h`
Purpose: SPARC poll flag additions/aliases. Important symbols: `POLLWRNORM`, `POLLWRBAND`, `POLLMSG`, `POLLREMOVE`, `POLLRDHUP`. Integration/risk/study: thin wrapper over generic poll definitions.

## `sources/bpf-next/arch/sparc/include/uapi/asm/posix_types.h`
Purpose: arch-specific base typedefs used by generic POSIX types. Important symbols: 64-bit `__kernel_long_t`/`__kernel_old_timeval` path and 32-bit `__kernel_size_t`, uid/gid/mode/dev types. Integration/risk/study: compile-time width changes here drive many other UAPI struct layouts.

## `sources/bpf-next/arch/sparc/include/uapi/asm/psr.h`
Purpose: SPARC V8 processor status register bit definitions. Important symbols: `PSR_*` masks, shifts, and implementation/version constants such as `PSR_IMPL_TI` and `PSR_IMPL_LEON`. Integration/risk/study: this is low-level ABI material for ptrace, traps, and compatibility code.

## `sources/bpf-next/arch/sparc/include/uapi/asm/psrcompat.h`
Purpose: SPARC64 compatibility helpers for synthesizing old 32-bit PSR views from V9 state. Important symbols: old `PSR_*` masks, fake `PSR_V8PLUS`, `PSR_XCC`, `tstate_to_psr()`, and `psr_to_tstate_icc()`. Integration/risk/study: compatibility depends on correct ICC/XCC bit remapping and the fake impl/version marker.

## `sources/bpf-next/arch/sparc/include/uapi/asm/pstate.h`
Purpose: V9 register bitfield definitions for `PSTATE`, `TSTATE`, `FPRS`, version register, and compatibility feature register. Important symbols: `PSTATE_*`, `TSTATE_*`, `FPRS_*`, `VERS_*`, `CFR_*`; dependency is `linux/const.h`. Integration/risk/study: heavily used by trap/entry/crypto/ADI code; `IG` and `MCDE` intentionally overlap numerically on different CPU families.

## `sources/bpf-next/arch/sparc/include/uapi/asm/ptrace.h`
Purpose: core ptrace/trapframe/register-window UAPI for SPARC32 and SPARC64. Important symbols: `struct pt_regs`, `pt_regs32`, `reg_window*`, stack-frame layouts, offset macros (`PT_*`, `RW_*`, `SF_*`), and SPARC ptrace request numbers. Integration/risk/study: this is a major binary interface consumed by assembly, ptrace, unwinding, and signal code; offset drift would be catastrophic.

## `sources/bpf-next/arch/sparc/include/uapi/asm/resource.h`
Purpose: SPARC resource-limit numbering overrides. Important symbols: SPARC ordering for `RLIMIT_NOFILE` and `RLIMIT_NPROC`, plus 32-bit `RLIM_INFINITY`. Integration/risk/study: small compatibility header, but resource IDs are user-visible ABI.

## `sources/bpf-next/arch/sparc/include/uapi/asm/sembuf.h`
Purpose: SPARC `semid64_ds` userspace layout. Important symbols: time fields split by word size and semaphore-array metadata. Integration/risk/study: exact padding/layout is the only real concern.

## `sources/bpf-next/arch/sparc/include/uapi/asm/setup.h`
Purpose: UAPI placeholder for setup constants. Important symbols/config: `COMMAND_LINE_SIZE` is 2048 on 64-bit and 256 on 32-bit. Integration/risk/study: affects boot-argument buffer sizing in userspace-visible headers.

## `sources/bpf-next/arch/sparc/include/uapi/asm/shmbuf.h`
Purpose: SPARC shared-memory UAPI structures. Important symbols: `shmid64_ds` and `shminfo64` with 32/64-bit time layout differences. Integration/risk/study: like other SysV IPC headers, padding and field widths matter more than logic.

## `sources/bpf-next/arch/sparc/include/uapi/asm/sigcontext.h`
Purpose: retained placeholder UAPI file for signal context. Important symbols/config: none. Integration/risk/study: the comment makes clear it exists only so the header remains present.

## `sources/bpf-next/arch/sparc/include/uapi/asm/siginfo.h`
Purpose: SPARC siginfo customization layer. Important symbols: `__ARCH_SI_BAND_T int` for 64-bit and `SI_NOINFO`. Integration/risk/study: otherwise delegates to generic siginfo, so the main ABI point is `si_band` typing.

## `sources/bpf-next/arch/sparc/include/uapi/asm/signal.h`
Purpose: SPARC signal-numbering, subcode, signal-set, and sigaction UAPI. Important symbols: SunOS-compatible signal values/subsignals, `_NSIG` selection logic, `__new_sigset_t`, `sigstack`, `stack_t`, SPARC `SA_*` mappings, and user-visible sigaction layouts. Integration/risk/study: this is a dense compatibility header; signal numbering diverges from many other Linux arches, and 32-vs-64-bit `_NSIG_BPW` affects mask layout.

## `sources/bpf-next/arch/sparc/include/uapi/asm/socket.h`
Purpose: SPARC socket option numbering and timestamp/time64 selection macros. Important symbols: `SO_*`/`SCM_*` values, security-level options, and old/new `SO_TIMESTAMP*`/`SO_RCVTIMEO*` remapping based on word size and `time_t`. Integration/risk/study: the time-related macros are the main subtlety because they hide ABI selection logic from userspace.

## `sources/bpf-next/arch/sparc/include/uapi/asm/stat.h`
Purpose: SPARC `stat`/`stat64` structure definitions for 32-bit and 64-bit ABIs. Important symbols: both struct layouts and `STAT_HAVE_NSEC` on 32-bit. Integration/risk/study: exact field ordering and width differences are compatibility-critical, especially around timestamps and device/inode sizes.

## `sources/bpf-next/arch/sparc/include/uapi/asm/swab.h`
Purpose: arch-optimized byte-swap loads for SPARC64. Important symbols: `__arch_swab16p`, `__arch_swab32p`, `__arch_swab64p`, using little-endian ASI loads via `ASI_PL`; 32-bit falls back to generic `__SWAB_64_THRU_32__`. Integration/risk/study: these helpers assume SPARC64 ASI semantics and are sensitive to pointer alignment and inline-asm constraints.

## `sources/bpf-next/arch/sparc/include/uapi/asm/termbits.h`
Purpose: SPARC terminal-mode structures and bit definitions. Important symbols: `termios`, `termios2`, `ktermios`, `tcflag_t` width switch, `NCCS`, baud/flag/modem-line constants, and `TCSANOW` family. Integration/risk/study: the kernel/user `c_cc` size difference is intentional, and `tcflag_t` width differs between 32-bit and 64-bit ABIs.

## `sources/bpf-next/arch/sparc/include/uapi/asm/termios.h`
Purpose: legacy termios compatibility types around the main `termbits` definitions. Important symbols: `sgttyb`, `tchars`, `ltchars`, `winsize`, and `termio`. Integration/risk/study: mostly ABI baggage for older tty interfaces and compat ioctls.

## `sources/bpf-next/arch/sparc/include/uapi/asm/traps.h`
Purpose: trap-table encoding helpers and SPARC trap-number definitions. Important symbols: instruction-generation macros like `SPARC_BRANCH`, hardware/software trap constants, SunOS compatibility aliases, and helper predicates (`BAD_TRAP_P`, `HW_TRAP_P`, `SCALL_TRAP_P`). Integration/risk/study: comments note branch-macro assumptions about vector placement, which matters for boot-time trap patching.

## `sources/bpf-next/arch/sparc/include/uapi/asm/uctx.h`
Purpose: SPARC64 `getcontext`/`setcontext` register-state layouts. Important symbols: `MC_*` register indices, `mc_fpu`, `mcontext_t`, and `ucontext`. Integration/risk/study: pure userspace ABI surface for context switching and signal/runtime support.

## `sources/bpf-next/arch/sparc/include/uapi/asm/unistd.h`
Purpose: select generated syscall-number header for 32-bit or 64-bit SPARC and define arch feature bits. Important symbols/config: `__32bit_syscall_numbers__` logic, inclusion of `unistd_32.h`/`unistd_64.h`, and `KERN_FEATURE_MIXED_MODE_STACK`. Integration/risk/study: this is the root UAPI include for syscall numbers.

## `sources/bpf-next/arch/sparc/include/uapi/asm/utrap.h`
Purpose: SPARC64 user-trap ID definitions. Important symbols: `UT_*` trap codes, `UTH_NOCHANGE`, and handler typedefs. Integration/risk/study: used by userspace trap-handling APIs; numeric stability matters.

## `sources/bpf-next/arch/sparc/include/uapi/asm/watchdog.h`
Purpose: Solaris-compatible watchdog UAPI layered on Linux watchdog support. Important symbols: `WIOCSTART`, `WIOCSTOP`, `WIOCGSTAT`, and `WD_*` status bits. Integration/risk/study: compatibility-focused, with ioctl values keyed off `WATCHDOG_IOCTL_BASE`.

## `sources/bpf-next/arch/sparc/kernel/Makefile`
Purpose: build manifest for `arch/sparc/kernel`. Important symbols/config: `CPPFLAGS_vmlinux.lds`, `obj-y`/`obj-$(CONFIG_*)` selections for 32-bit vs 64-bit code, LDOM/VIO objects, perf/audit/compat pieces, and `CFLAGS_REMOVE_*` for ftrace exclusions. Integration/risk/study: this shows the subsystem graph; notably `adi_64.o`, `vio.o`, `ldc.o`, `chmc.o`, `audit.o`, and compat audit are all config-gated here.

## `sources/bpf-next/arch/sparc/kernel/adi_64.c`
Purpose: SPARC64 ADI/SSM enablement and swapped-page tag preservation. Important symbols: global `adi_state`, `mdesc_adi_init()`, descriptor alloc/find/free helpers, `adi_save_tags()`, `adi_restore_tags()`, and `TAG_STORAGE_PAGES`; dependencies include machine-description parsing, MM context tag storage, PTE physical-address extraction, and ASI `ASI_MCD_REAL` loads/stores. Integration/risk/study: this bridges firmware-advertised ADI capability to per-page swap behavior; the allocation/hole-finding logic is intricate, uses `GFP_NOWAIT`, and intentionally disables ADI if tag width exceeds 4 bits.

## `sources/bpf-next/arch/sparc/kernel/apc.c`
Purpose: APC platform driver and misc-device implementation for old SPARC power-management hardware. Important symbols: global mapped `regs`, `apc_ioctl()`, `apc_swift_idle()`, `apc_setup("apc=noidle")`, probe-time `misc_register()`, and optional `sparc_idle` hook installation. Integration/risk/study: it binds OF node `"power-management"` and exposes the UAPI from `apc.h`; visible risks are the global single-device design, lack of locking around register I/O, and absence of remove/shutdown cleanup in this file.

## `sources/bpf-next/arch/sparc/kernel/asm-offsets.c`
Purpose: generate assembly-visible structure offsets at build time. Important symbols: `DEFINE`/`OFFSET` emissions for `task_struct.thread`, `mm_struct.context`, `vm_area_struct.vm_mm`, and hibernation `saved_context` fields on SPARC64. Integration/risk/study: assembly entry/suspend code depends on these generated constants; config guards show only a small subset is needed here.

## `sources/bpf-next/arch/sparc/kernel/audit.c`
Purpose: native SPARC audit syscall classification and audit-class registration. Important symbols: native `dir_class`/`read_class`/`write_class`/`chattr_class`/`signal_class`, `audit_classify_arch()`, `audit_classify_syscall()`, and `audit_classes_init()`. Integration/risk/study: this wires SPARC syscall numbers into the generic audit framework and conditionally registers 32-bit compat classes when `CONFIG_COMPAT` is enabled.

## `sources/bpf-next/arch/sparc/kernel/auxio_32.c`
Purpose: 32-bit SPARC AUXIO probing and control, plus sun4m power-register probing. Important symbols: exported `auxio_register`, `get_auxio()`, `set_auxio()`, `auxio_probe()`, `auxio_power_probe()`, and `auxio_power_register`; dependencies include PROM tree walking, SBus I/O, and CPU model checks. Integration/risk/study: early boot and drivers rely on this global mapping; the code is platform-fragile by design and will `panic()` on unsupported machines for writes.

## `sources/bpf-next/arch/sparc/kernel/auxio_64.c`
Purpose: 64-bit AUXIO platform driver with LED/LTE helpers for EBus/SBus variants. Important symbols: exported `auxio_register`, `auxio_set_led()`, `auxio_set_lte()`, internal read-modify-write helpers, `auxio_probe()`, and `fs_initcall(auxio_init)`. Integration/risk/study: integration is via OF node `"auxio"` and global helper APIs; the implementation distinguishes bus type by parent node name and uses different register widths/masks.

## `sources/bpf-next/arch/sparc/kernel/btext.c`
Purpose: very-early framebuffer text console used during boot. Important symbols: display property parsing in `btext_initialize()`, glyph rendering in `draw_byte_*()`, `btext_console`, and `btext_find_display()`. Integration/risk/study: this depends on PROM display properties and `font_sun_8x16`; the code explicitly lacks PCI `reg` parsing and uses wraparound instead of scrolling because `NO_SCROLL` is defined.

## `sources/bpf-next/arch/sparc/kernel/central.c`
Purpose: Sunfire/Starfire central FHC and clock-board platform drivers, mainly to map control regs and spawn LED child devices. Important symbols: `clock_board`/`fhc` structs, slot-count logic, `clock_board_probe()`, `fhc_probe()`, and `sunfire_init()`. Integration/risk/study: these drivers consume OF resources and expose LED resources as synthetic platform devices; cleanup/remove paths are absent here, so lifetime is effectively boot-long.

## `sources/bpf-next/arch/sparc/kernel/cherrs.S`
Purpose: low-level trap vectors and handlers for Cheetah-family ECC, parity, and deferred error handling. Important symbols: `cheetah_*_trap_vector*`, `do_dcpe_tl1`, `do_icpe_tl1`, `__cheetah_log_error`, and C-side handoff stubs like `c_fast_ecc`; dependencies include many ASIs, cache-control registers, trap-entry helpers, and external C handlers/log buffers. Integration/risk/study: this is trap-table patch material, extremely CPU-specific, and correctness depends on precise trap-level, cache, and interrupt-global handling.

## `sources/bpf-next/arch/sparc/kernel/chmc.c`
Purpose: UltraSPARC-III memory-controller driver and DIMM-location decoder for ECC reporting, supporting both Safari and JBUS controllers. Important symbols: `chmc`/`jbusmc` state, `mc_list_*()`, syndrome-to-pin/DIMM mapping helpers, register decode logic, `*_print_dimm()`, controller probes, and `register_dimm_printer()`. Integration/risk/study: the key integration role is translating physical-address/syndrome data into board DIMM labels using OF `memory-layout`; risks include heavy dependence on undocumented property formats, CPU-specific ASI access paths, and a visible locking inconsistency where `chmc_destroy()` uses plain `list_del()` instead of the locked helper.

## `sources/bpf-next/arch/sparc/kernel/compat_audit.c`
Purpose: 32-bit compat audit syscall classification tables for SPARC64 compat mode. Important symbols: `sparc32_*_class[]` arrays and `sparc32_classify_syscall()`, built with `__32bit_syscall_numbers__`. Integration/risk/study: this is the compat sidecar consumed by `audit.c` and mirrors native classification policy against 32-bit syscall numbering.

## `sources/bpf-next/arch/sparc/kernel/cpu.c`
Purpose: CPU/FPU/PMU identification, `/proc/cpuinfo` generation, and some parity-error counters on SPARC64. Important symbols: `manufacturer_info[]`, `set_cpu_and_fpu()`, `cpuinfo_op`, `cpu_type_probe()`, sun4v chip-name mapping, and exported per-CPU `__cpu_data`. Integration/risk/study: it ties low-level PSR/VER probing to user-visible reporting and PMU naming; the large table is static knowledge and can go stale for unknown implementations.

## `sources/bpf-next/arch/sparc/kernel/cpumap.c`
Purpose: build a CPU-topology tree and map abstract work indices to CPUs with Niagara-aware spreading. Important symbols: `cpuinfo_tree`/`cpuinfo_node`, `build_cpuinfo_tree()`, rover iteration logic, `map_to_cpu()`, `cpu_map_rebuild()`, and Niagara vs generic traversal policies. Integration/risk/study: this is scheduler/placement support code that depends on sorted CPU topology data in `__cpu_data`; if tree build fails it falls back to simple round robin.

## `sources/bpf-next/arch/sparc/kernel/cpumap.h`
Purpose: public interface for the CPU distribution mapper. Important symbols: `cpu_map_rebuild()`, `map_to_cpu()`, and `cpu_map_init()` with SMP/no-SMP branches. Integration/risk/study: thin wrapper; on UP it collapses to `raw_smp_processor_id()`.

## `sources/bpf-next/arch/sparc/kernel/devices.c`
Purpose: initial PROM device-tree scan for CPU nodes and early auxiliary hardware on 32-bit SPARC. Important symbols: CPU-node search helpers (`cpu_find_by_instance`, `cpu_find_by_mid`, `cpu_get_hwmid`) and `device_scan()` calling `auxio_probe()`/`auxio_power_probe()`. Integration/risk/study: this is early boot enumeration code tied to PROM tree structure; it special-cases `sun4m` and `sun4d` CPU-ID properties and halts if a boot CPU node cannot be found in the non-SMP path.
