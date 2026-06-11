## `sources/bpf-next/include/uapi/asm-generic/siginfo.h`
Purpose: generic UAPI definition of `siginfo_t`, `sigevent_t`, and signal-code namespaces used by signal delivery syscalls and libc wrappers.

- Important symbols/config: `sigval_t`; `SI_MAX_SIZE`; arch override hooks `__ARCH_SI_BAND_T`, `__ARCH_SI_CLOCK_T`, `__ARCH_SI_ATTRIBUTES`, `__ARCH_HAS_SWAPPED_SIGINFO`; `union __sifields`; accessor macros like `si_pid`, `si_addr`, `si_pkey`; `SI_*`, `ILL_*`, `FPE_*`, `SEGV_*`, `BUS_*`, `TRAP_*`, `CLD_*`, `POLL_*`, `SYS_*`, `SIGEV_*`.
- Dependencies: `linux/compiler.h` for `__user`/alignment helpers, `linux/types.h` for kernel-sized scalar types.
- Integration role: foundational ABI for `rt_sigaction`, `rt_sigqueueinfo`, `waitid`, POSIX timers, seccomp/SYS signals, perf trap reporting, and userspace signal handlers.
- Risks: explicitly ABI-fragile; comments warn that adding 64-bit or higher-alignment fields can break 32-bit layout. `si_code` sign semantics are overloaded (`SI_FROMUSER`, `SI_FROMKERNEL`). Nested fault payloads depend on careful padding via `__ADDR_BND_PKEY_PAD`.
- Study notes: track how `siginfo_t` is “fixed-size union + accessor macros”; understand swapped field order for some arches and how `sigevent_t` pads to `SIGEV_MAX_SIZE`.

## `sources/bpf-next/include/uapi/asm-generic/signal-defs.h`
Purpose: generic signal action flag definitions and userspace-visible handler typedefs shared by arch signal headers.

- Important symbols/config: `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_UNSUPPORTED`, `SA_EXPOSE_TAGBITS`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`; aliases `SA_NOMASK`, `SA_ONESHOT`; mask ops `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`; handler types `__sighandler_t`, `__sigrestore_t`; sentinel handlers `SIG_DFL`, `SIG_IGN`, `SIG_ERR`.
- Dependencies: `linux/compiler.h` for `__user` and `__force`.
- Integration role: consumed by `asm-generic/signal.h` and arch headers to define `struct sigaction` behavior and signal-mask APIs.
- Risks: many values are conditionally defined to allow arch overrides; consumers must not assume unused bit ranges are free because comments reserve several for architecture-specific meaning.
- Study notes: `SA_UNSUPPORTED` exists as a probing aid for old-kernel behavior, not a usable runtime feature.

## `sources/bpf-next/include/uapi/asm-generic/signal.h`
Purpose: generic UAPI signal numbers, `sigset_t`, `struct sigaction`, and alt-stack type definitions.

- Important symbols/config: `_NSIG=64`, `_NSIG_WORDS`; standard `SIG*` numeric assignments including `SIGRTMIN=32`; fallback stack sizes `MINSIGSTKSZ`, `SIGSTKSZ`; `sigset_t`; `old_sigset_t`; `struct sigaction`; `stack_t`.
- Dependencies: `linux/types.h`; `asm-generic/signal-defs.h`; optional `SA_RESTORER`.
- Integration role: main architecture-neutral signal-number contract for libc, syscall wrappers, and code using `sigaction`, `sigaltstack`, or signal masks.
- Risks: signal numbers are ABI constants; `SIGRTMAX` remains overrideable. `sa_mask` is intentionally last for extensibility. `SA_RESTORER` alters struct layout.
- Study notes: this file is the bridge between low-level flag defs and high-level signal/user-context structs.

## `sources/bpf-next/include/uapi/asm-generic/socket.h`
Purpose: generic socket-option number registry for `getsockopt`/`setsockopt`, including time64 transition aliases.

- Important symbols/config: `SOL_SOCKET`; many `SO_*` options through `SO_INQ`; SCM aliases like `SCM_WIFI_STATUS`, `SCM_TXTIME`, `SCM_DEVMEM_LINEAR`; old/new timestamp and timeout option numbers; userspace alias macros `SO_TIMESTAMP`, `SO_RCVTIMEO`, etc. selected by word size / `time_t` size.
- Dependencies: `linux/posix_types.h`, `asm/sockios.h`; userspace alias logic also depends on `__BITS_PER_LONG`, `__kernel_long_t`, `time_t`.
- Integration role: shared ABI numbering for all socket families and libc wrappers, plus compat-safe selection of old vs new time-bearing sockopts.
- Risks: many numbers are arch-conditional (`SO_PASSCRED` block). The `sizeof(time_t)` ternary macros are ABI-sensitive and can differ between libc models (notably x32/ILP32).
- Study notes: separate “number assignment” from “userspace alias chosen for y2038-safe layout”.

## `sources/bpf-next/include/uapi/asm-generic/sockios.h`
Purpose: generic socket ioctl number definitions.

- Important symbols/config: `FIOSETOWN`, `SIOCSPGRP`, `FIOGETOWN`, `SIOCGPGRP`, `SIOCATMARK`, `SIOCGSTAMP_OLD`, `SIOCGSTAMPNS_OLD`.
- Dependencies: none beyond include guard.
- Integration role: used by socket ioctl paths and by `asm-generic/socket.h` consumers needing ioctl numbers alongside sockopt numbers.
- Risks: only old timestamp ioctl values are present here; newer time64 handling lives elsewhere.
- Study notes: this is a minimal numeric ABI header, not a behavioral spec.

## `sources/bpf-next/include/uapi/asm-generic/stat.h`
Purpose: generic `stat`/`stat64` structure layouts for new architectures.

- Important symbols/config: `STAT_HAVE_NSEC`; `struct stat`; conditional `struct stat64` for 32-bit or `__ARCH_WANT_STAT64`.
- Dependencies: `asm/bitsperlong.h`.
- Integration role: syscall ABI backing `stat`, `fstat`, `newfstatat`, compat shims, and libc struct translations.
- Risks: layout is frozen and padded deliberately; time fields differ between `stat` and `stat64` (`long`/`long long` vs `int`-based time members in compat struct). Wrong arch selection breaks user/kernel struct agreement.
- Study notes: comment explains philosophy: 64-bit arches use `stat`, 32-bit arches generally use `stat64`.

## `sources/bpf-next/include/uapi/asm-generic/statfs.h`
Purpose: generic filesystem-stat structure layouts for native and compat ABIs.

- Important symbols/config: `__statfs_word` selection based on word size; `struct statfs`; `ARCH_PACK_STATFS64`; `struct statfs64`; `ARCH_PACK_COMPAT_STATFS64`; `struct compat_statfs64`.
- Dependencies: `linux/types.h`, `__BITS_PER_LONG`.
- Integration role: ABI for `statfs`/`fstatfs` and compat variants, with arch hooks to suppress unwanted tail padding.
- Risks: signedness/size of `__statfs_word` intentionally varies; packing macros are arch override points and must match syscall marshalling exactly.
- Study notes: native `statfs64` is not just “wider counts”; it also preserves arch-specific packing constraints for ABI compatibility.

## `sources/bpf-next/include/uapi/asm-generic/swab.h`
Purpose: defines whether 32-bit targets may implement 64-bit byte-swaps via 32-bit operations.

- Important symbols/config: `__SWAB_64_THRU_32__` under 32-bit + GNU C/non-strict ANSI or kernel build.
- Dependencies: `asm/bitsperlong.h`.
- Integration role: low-level compile-time capability flag used by endian/byteswap helpers elsewhere.
- Risks: depends on compiler mode; user builds under strict ANSI on 32-bit won’t get the macro.
- Study notes: no functions here, just a policy macro for later headers.

## `sources/bpf-next/include/uapi/asm-generic/termbits-common.h`
Purpose: shared termios scalar typedefs and common flag/rate constants.

- Important symbols/config: `cc_t`, `speed_t`; input flags like `IGNBRK`, `ICRNL`; output flags like `OPOST`; base baud constants `B0..B38400`; modem/control bits `ADDRB`, `CMSPAR`, `CRTSCTS`; flow and flush constants `TCOOFF..TCION`, `TCIFLUSH..TCIOFLUSH`.
- Dependencies: none.
- Integration role: base layer for `termbits.h` and terminal ioctl/tty ABI definitions.
- Risks: constants are part of long-lived userspace ABI; later headers extend rather than replace them.
- Study notes: split between “common” and full `termbits.h` keeps core flag namespace reusable.

## `sources/bpf-next/include/uapi/asm-generic/termbits.h`
Purpose: main generic termios structure definitions and expanded tty flag/baud constants.

- Important symbols/config: `tcflag_t`; `NCCS=19`; `struct termios`, `termios2`, `ktermios`; control-character indices `VINTR..VEOL2`; extra flag bits like `IXON`, `IUTF8`, `ONLCR`; baud/mode masks `CBAUD`, `CSIZE`, `BOTHER`, extended baud values up to `B4000000`; local flags `ISIG`, `ICANON`, `ECHO`, `EXTPROC`; `TCSANOW..TCSAFLUSH`.
- Dependencies: `asm-generic/termbits-common.h`.
- Integration role: tty configuration ABI for `tcgetattr`/`tcsetattr`-style interfaces and ioctl structs.
- Risks: `termios`, `termios2`, and `ktermios` are similar but not interchangeable; incorrect use of `BOTHER`/extended baud masks can misencode speeds.
- Study notes: `termios2`/`ktermios` add explicit `c_ispeed` and `c_ospeed`, unlike classic `termios`.

## `sources/bpf-next/include/uapi/asm-generic/termios.h`
Purpose: generic termios-adjacent UAPI for window sizing, legacy `termio`, and modem-line bits.

- Important symbols/config: `struct winsize`; `NCC=8`; `struct termio`; modem bits `TIOCM_*` and aliases `TIOCM_CD`, `TIOCM_RI`.
- Dependencies: `asm/termbits.h`, `asm/ioctls.h`.
- Integration role: complements `termbits.h` for ioctl payloads like `TIOCGWINSZ` and legacy tty interfaces.
- Risks: `termio` is smaller and legacy; mixing it with `termios` layouts is unsafe.
- Study notes: comments emphasize new architectures should prefer this generic header to avoid ABI drift.

## `sources/bpf-next/include/uapi/asm-generic/types.h`
Purpose: generic UAPI integer model selector.

- Important symbols/config: pulls in `asm-generic/int-ll64.h`; comment states the kernel uses the int-ll64 model everywhere here.
- Dependencies: `asm-generic/int-ll64.h`.
- Integration role: centralizes baseline fixed-width integer typedef exposure for arch UAPI headers.
- Risks: tiny file, but extremely foundational; any divergence in included type model would cascade across all UAPI structs.
- Study notes: this is a policy include, not a type-definition site itself.

## `sources/bpf-next/include/uapi/asm-generic/ucontext.h`
Purpose: generic `ucontext` layout used for signal frame and user-context restoration APIs.

- Important symbols/config: `struct ucontext` with `uc_flags`, `uc_link`, `uc_stack`, `uc_mcontext`, `uc_sigmask`.
- Dependencies: implicit external definitions of `stack_t`, `struct sigcontext`, `sigset_t`; not provided here.
- Integration role: glues signal-stack state, machine context, and signal mask into the userspace context ABI used by signal handlers and context-switching facilities.
- Risks: depends on include order / surrounding arch headers for missing type definitions. `uc_sigmask` is intentionally last for extensibility.
- Study notes: this header is only the generic shell; arch-specific `sigcontext` supplies the CPU register payload.

## `sources/bpf-next/include/uapi/asm-generic/unistd.h`
Purpose: master generic syscall-number table and syscall-dispatch macro layer for new architectures.

- Important symbols/config: dispatch macros `__SYSCALL`, `__SC_3264`, `__SC_COMP`, `__SC_COMP_3264`; hundreds of `__NR_*` assignments; arch feature gates like `__ARCH_WANT_TIME32_SYSCALLS`, `__ARCH_WANT_RENAMEAT`, `__ARCH_NOMMU`, `__ARCH_WANT_MEMFD_SECRET`; final `__NR_syscalls 472`; alias remapping between `__NR3264_*` and legacy names.
- Dependencies: `asm/bitsperlong.h`; downstream expansion requires syscall symbol names such as `sys_openat2`, `compat_sys_*`.
- Integration role: canonical numbering and compat selection layer for syscall tables, libc syscall stubs, seccomp filters, tracing tools, and generated syscall metadata.
- Risks: this is pure ABI surface. Conditional inclusion around time32/time64 and 32/64 duals is easy to misread; wrong macro environment yields different exported numbers/names. Unassigned gaps are intentional.
- Study notes: read it as a code generator input, not just constants. `__NR3264_*` entries abstract one slot whose implementation name depends on ABI width.

## `sources/bpf-next/include/uapi/cxl/features.h`
Purpose: UAPI for CXL mailbox “feature” commands, especially Get Supported Features / Get Feature / Set Feature payloads.

- Important symbols/config: `__uapi_uuid_t` with kernel-side aliasing to `uuid_t`; packed structs `cxl_mbox_get_sup_feats_in`, `cxl_feat_entry`, `cxl_mbox_get_sup_feats_out`, `cxl_mbox_get_feat_in`, `cxl_mbox_set_feat_in`; effect bits `CXL_CMD_*`; feature flags `CXL_FEATURE_F_*`; enums `cxl_get_feat_selection`, `cxl_set_feat_flag_data_transfer`; transfer mask macros.
- Dependencies: `linux/types.h`; kernel-only `linux/uuid.h`; macros like `BIT`, `GENMASK`, `__struct_group`, `__counted_by_le`.
- Integration role: defines binary mailbox payloads for userspace tooling speaking to CXL device feature-management commands.
- Risks: packed layout and UUID alignment comments matter; flexible arrays are length-driven by little-endian count fields. Requires careful reserved-field zeroing. Kernel-only type substitution means mixed kernel/userspace compilation must respect alignment note.
- Study notes: command-effect bitfields and version fields are central for negotiating mutable vs persistent feature behavior.

## `sources/bpf-next/include/uapi/drm/amdgpu_drm.h`
Purpose: large public UAPI surface for the AMDGPU DRM driver: GEM/VM/CS/context/user queue/info ioctls and all associated structs/flags.

- Important symbols/config: ioctl IDs `DRM_AMDGPU_*` and `DRM_IOCTL_AMDGPU_*`; memory domains `AMDGPU_GEM_DOMAIN_*`; create flags `AMDGPU_GEM_CREATE_*`; BO list ops; context ops/priorities/reset flags; user queue create/free ops and MQD payload structs; sync/wait structs; VM ops and VA mapping flags; hardware IP ids `AMDGPU_HW_IP_*`; CS chunk ids and chunk payload structs; fence export enum; `AMDGPU_INFO_*` query namespaces and their many subqueries; numerous info-return structs such as `drm_amdgpu_info_device`, `drm_amdgpu_info_hw_ip`.
- Dependencies: base `drm.h`; standard Linux integer typedefs via that include; many IOCTL macros from DRM core.
- Integration role: userspace/kernel contract for Mesa, ROCm-adjacent tooling, profiling tools, queue management, BO allocation/mapping, VM updates, GPU submission, fence/syncobj integration, and device capability discovery.
- Risks: extremely ABI-dense. Many fields are raw user pointers cast as `__u64`; sizes/alignments and array counts must match exactly. Flag namespaces overlap by sub-API. Some interfaces are explicitly unstable in quality rather than ABI, e.g. `AMDGPU_GEM_USERPTR`. Query structs often depend on subquery interpretation.
- Study notes: useful mental split is: allocation (`GEM_*`), execution (`CS`, `WAIT_*`, user queues), address space (`VM`, `GEM_VA`), control (`CTX`, `SCHED`), and introspection (`INFO`).

## `sources/bpf-next/include/uapi/drm/amdxdna_accel.h`
Purpose: public DRM UAPI for AMD XDNA/NPU acceleration: hardware contexts, BOs, command execution, telemetry, and state/configuration queries.

- Important symbols/config: invalid-handle sentinels; QoS priorities `AMDXDNA_QOS_*`; ioctl id enum `DRM_AMDXDNA_*`; QoS struct; HW context create/destroy/config structs; CU config payloads with `__counted_by`; BO types `AMDXDNA_BO_*`; VA table structs; BO create/info/sync structs; command types `AMDXDNA_CMD_*`; rich query structs for AIE metadata, clocks, sensors, HW contexts, firmware, telemetry; array query API `amdxdna_drm_get_array`; set-state params `DRM_AMDXDNA_SET_*`; final `DRM_IOCTL_AMDXDNA_*` definitions.
- Dependencies: `linux/stddef.h`, `drm.h`; DRM ioctl macros; Linux integer types.
- Integration role: contract for userspace runtimes controlling AMD XDNA hardware resources, memory, execution queues, diagnostics, and power/preemption state.
- Risks: many pointers are opaque `__u64` userspace addresses; multiple query/set calls multiplex parameter-specific payloads into one ioctl, so caller/kernel must agree on `param`-to-struct mapping. Extensive MBZ padding fields imply strict validation.
- Study notes: API design is heavily “typed union by param enum”; review each `param` namespace before decoding any payload.

## `sources/bpf-next/include/uapi/drm/armada_drm.h`
Purpose: compact UAPI for Armada DRM GEM object creation, mmap offset retrieval, and pwrite.

- Important symbols/config: ioctl ids `DRM_ARMADA_GEM_CREATE`, `DRM_ARMADA_GEM_MMAP`, `DRM_ARMADA_GEM_PWRITE`; helper macro `ARMADA_IOCTL`; payload structs `drm_armada_gem_create`, `drm_armada_gem_mmap`, `drm_armada_gem_pwrite`.
- Dependencies: `drm.h`.
- Integration role: minimal driver-specific extension over DRM core for BO allocation and CPU-side writes.
- Risks: small API, but pointer-like field `ptr` and 64-bit `addr/offset` must match ioctl direction and userspace expectations precisely.
- Study notes: unlike newer DRM UAPIs, this one is intentionally narrow and lacks rich feature negotiation.

## `sources/bpf-next/include/uapi/drm/asahi_drm.h`
Purpose: modern, extensible DRM UAPI for Apple GPU support in Asahi Linux: params, VMs, GEMs, queueing, binding, and command submission.

- Important symbols/config: ioctl id enum `drm_asahi_ioctl_id`; `drm_asahi_params_global` and `drm_asahi_feature`; VM create/destroy structs; GEM create/mmap/bind-object structs with flags; bind op structs and `drm_asahi_vm_bind`; queue create/destroy with priorities; sync item structs; flat command-buffer model using `drm_asahi_cmd_header`; synthetic attachment commands; render/compute payload structs (`drm_asahi_cmd_render`, `drm_asahi_cmd_compute`); timestamp/helper/ZLS/background program helper structs; `DRM_IOCTL_ASAHI_*` enum constants.
- Dependencies: `drm.h`; DRM IOCTL macros and integer typedefs.
- Integration role: full userspace/kernel boundary for Mesa/driver stack on Apple GPUs, including VM-managed address spaces and firmware-oriented render/compute submission.
- Risks: strong zero-padding/MBZ discipline is part of extensibility contract. Command buffer is a packed protocol without unions in extensible structs by design. Many fields are literal hardware register values; correctness depends on userspace assembling them consistently.
- Study notes: the header itself documents its ABI philosophy well. Key concepts are VM-private BOs, flat submit buffers, explicit queue priorities, and synthetic attachment commands for firmware hints.

## `sources/bpf-next/include/uapi/drm/drm.h`
Purpose: core cross-driver DRM UAPI header defining generic ioctls, shared structs, capabilities, syncobj APIs, GEM handle conventions, events, and ioctl-number macros.

- Important symbols/config: core typedefs (`drm_handle_t`, `drm_context_t`, etc.); classic legacy structs (`drm_version`, `drm_map`, `drm_dma`, `drm_lock`, AGP/SG types); GEM structs `drm_gem_close`, `drm_gem_open`, `drm_prime_handle`; capability ids `DRM_CAP_*` and client caps `DRM_CLIENT_CAP_*`; syncobj structs and flags; CRTC sequence/event structs; ioctl builders `DRM_IO*`; huge ioctl namespace from `DRM_IOCTL_VERSION` through syncobj and KMS ioctls; device-specific window `DRM_COMMAND_BASE..DRM_COMMAND_END`; event types `DRM_EVENT_*`.
- Dependencies: platform-dependent type imports (`linux/types.h` + `asm/ioctl.h` on Linux, BSD fallbacks otherwise); later includes `drm_mode.h`.
- Integration role: universal base contract for all DRM drivers, exposing object lifetimes, PRIME sharing, KMS, synchronization, capabilities probing, and extension slots for driver-specific ioctls.
- Risks: mixes very old legacy DMA/AGP APIs with modern GEM/KMS/syncobj APIs; consumers must know which subset a driver actually supports. GEM handle lifetime rules are subtle, especially around duplicate imports and `GETFB2`. Capability values are stable ABI and version-sensitive.
- Study notes: treat this as three layers: legacy DRM, modern GEM/PRIME/KMS, and synchronization/event infrastructure. Driver-specific headers in this work item build directly on these macros and base structs.
