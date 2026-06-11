## `sources/bpf-next/tools/testing/selftests/vsock/vmtest.sh`
- Purpose: orchestrates virtio-vsock selftests across host, guest VM, and Linux network namespaces, emitting KTAP-compatible results and summary counters.
- Important symbols/config: `TEST_NAMES`/`TEST_DESCS` define the manifest; `USE_SHARED_VM` reuses one boot for basic VM tests; `NS_MODES=("local" "global")` drives namespace-mode coverage; `QEMU_*_PORT_FWD`, `KERNEL_CMDLINE`, `VSOCK_CID`, wait constants, and temp `PIDFILES` control VM lifecycle.
- Dependencies: `vng`, `qemu`, `busybox`, `ssh`, `ss`, `socat`, `nsenter`, `pkill`, `ip netns`, plus built `vsock_test` and `ktap_helpers.sh`.
- Integration role: wraps `vsock_test` and raw `socat` probes, boots VMs with custom QEMU args, sets up namespace inheritance via `/proc/sys/net/vsock/{ns_mode,child_ns_mode}`, and validates absence of new host/guest `Oops` or vsock warnings.
- Risks: heavy reliance on exact userspace tool behavior (`vng` version whitelist, `socat -V` feature strings, `ss` output parsing); many temp files/processes require cleanup correctness; several tests use `eval test_"${name}"`, dynamic SSH heredocs, and timing loops that can flake under slow boot or namespace setup issues.
- Study notes: shared-VM path is optimized for `vm_*` tests, while `ns_*` tests rebuild namespace topology per case; negative tests often assert failure by checking missing payload delivery rather than explicit errno.

## `sources/bpf-next/tools/testing/selftests/watchdog/Makefile`
- Purpose: minimal kselftest build file for the watchdog userspace test.
- Important symbols/config: `TEST_GEN_PROGS := watchdog-test` tells `../lib.mk` to build and install the generated binary.
- Dependencies: kselftest common rules from `../lib.mk`.
- Integration role: plugs a single C test into the selftests harness with no custom flags or extra sources.
- Risks/study notes: no per-target config here, so any platform-specific needs must live in `watchdog-test.c` or shared kselftest rules.

## `sources/bpf-next/tools/testing/selftests/watchdog/watchdog-test.c`
- Purpose: command-line exerciser for Linux watchdog device ioctls, status reporting, timeout/pretimeout controls, and keepalive behavior.
- Important symbols/config: global `fd`; magic-close byte `v = 'V'`; option tables `sopts`/`lopts`; feature/boot-status lookup tables `wdiof_status` and `wdiof_bootstatus`; `DEFAULT_PING_RATE`.
- Dependencies: Linux watchdog UAPI from `<linux/watchdog.h>`, writable watchdog device (default `/dev/watchdog`), root privileges for many operations.
- Integration role: validates that the opened file is a watchdog via `WDIOC_GETSUPPORT`, then executes requested ioctls in left-to-right order; absent one-shot options, it enters an infinite keepalive loop with signal handlers attempting magic close on exit.
- Risks: opens with `O_WRONLY`, so any driver requiring different access semantics will fail; `signal(SIGKILL, term)` is ineffective; mixed use of `WDIOF_*` and `WDIOS_*` values in `print_status()` assumes these bits can be interpreted uniformly; returns `0` even after many ioctl failures unless open/validation fails.
- Study notes: tool is closer to a manual conformance exerciser than an assertion-heavy test; “success” mostly means “operation issued and output printed.”

## `sources/bpf-next/tools/testing/selftests/wireguard/netns.sh`
- Purpose: exhaustive end-to-end WireGuard functional test across multiple network-namespace topologies, covering routing, roaming, MTU, NAT, crypto-RPF, nested tunnels, netlink IPC, lifetime cleanup, and more.
- Important symbols/config: namespace names `netns0/1/2`; helper wrappers `n0/n1/n2`, `ip0/ip1/ip2`, `waitiperf`, `waitncatudp`, `waitiface`; generated WireGuard keys and PSK; `configure_peers()` and `tests()` as reusable setup/traffic primitives.
- Dependencies: `bash` with `extglob`, `ip netns`, `wg`, `iperf3`, `ping/ping6`, `ss`, `ncat`, `iptables`, `/dev/kmsg`, and root/sysctl access.
- Integration role: this is the primary scenario script later embedded into the QEMU initramfs; it validates both data-plane behavior and control-plane correctness by checking `wg show`, `ip -stats`, sysctls, endpoint migration, and object destruction logs.
- Risks: highly stateful and timing-sensitive; mutates global sysctls like `/proc/sys/net/core/message_cost`, IPv4 forwarding, conntrack timeouts, rp_filter, DAD, etc.; many assertions depend on exact byte counters, endpoint strings, and kmsg lifecycle messages.
- Study notes: the script intentionally tolerates one known cross-namespace routing-loop limitation by printing a large error banner but continuing; later sections reconfigure the topology repeatedly instead of spawning fresh namespaces for each subtest.

## `sources/bpf-next/tools/testing/selftests/wireguard/qemu/Makefile`
- Purpose: cross-architecture build-and-run harness for booting a tiny kernel/initramfs under QEMU and executing `netns.sh` inside it.
- Important symbols/config: parameterized `ARCH`, `CHOST`, `QEMU_ARCH`, `KERNEL_ARCH`, `QEMU_MACHINE`, `KERNEL_BZIMAGE`; download macros `tar_download`/`file_download`; initramfs spec target `init-cpio-spec.txt`; `qemu` target checks for `success` in the result chardev.
- Dependencies: kernel source tree, musl cross toolchains, QEMU, `wget`, `sha256sum`, `flock`, and source tarballs for `iperf`, `bash`, `iproute2`, `iptables`, `nmap/ncat`, `iputils`, `wireguard-tools`.
- Integration role: assembles a reproducible guest image with just enough userspace to run `../netns.sh`; also exports kernel headers into the toolchain sysroot for userspace builds.
- Risks: architecture matrix is large and manual; many build steps patch upstream tarballs with `sed`; remote downloads and fixed hashes make this sensitive to mirror availability; QEMU success signaling depends on kernel cmdline `wg.success=` handling by `init.c`.
- Study notes: the initramfs contains static-ish minimal binaries rather than distro packages; `DEBUG_KERNEL` switches alternate config and larger guest RAM.

## `sources/bpf-next/tools/testing/selftests/wireguard/qemu/init.c`
- Purpose: PID 1 inside the WireGuard QEMU guest, responsible for bootstrapping the environment, running module selftests and `init.sh`, reporting success, and scanning kmemleak before poweroff.
- Important symbols/config: `poweroff()`, `panic()`, `print_banner()`, `mount_filesystems()`, `kmod_selftests()`, `launch_tests()`, `clear_leaks()`, `check_leaks()`.
- Dependencies: Linux proc/sysfs/debugfs, `/proc/kmsg`, `reboot()`, `/init.sh`, and a success device exposed via kernel cmdline `wg.success=...`.
- Integration role: converts a kernel boot into a deterministic test appliance: mounts required FSes, fakes RNG/time if absent, surfaces module selftest lines, executes the WireGuard namespace script, and writes `"success\n"` to the QEMU result chardev device.
- Risks: `poweroff()` uses `RB_AUTOBOOT`, so semantics depend on guest environment; success-device extraction rewrites the `wg.success=` token in-place and assumes `/dev/...` path length/layout; `sendfile()`-based kmemleak check treats any output as fatal.
- Study notes: signal-free “panic” path is central because this is PID 1; failure handling is intentionally loud and immediate.

## `sources/bpf-next/tools/testing/selftests/x86/Makefile`
- Purpose: multi-bitness build matrix for x86 userspace selftests, including 32-bit-on-64-bit coverage and target-specific extra objects/flags.
- Important symbols/config: `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, `CAN_BUILD_WITH_NOPIE` from `check_cc.sh`; target groups `TARGETS_C_BOTHBITS`, `*_32BIT_ONLY`, `*_64BIT_ONLY`, `*_32BIT_NEEDED`; pattern rules for `%_32` and `%_64`.
- Dependencies: working C compiler(s), optional multilib support, shared `helpers.h`, `../lib.mk`, and extra assembly files like `thunks.S`, `clang_helpers_*.S`, `xstate.c`.
- Integration role: decides what subset of x86 tests can be built on the host, emits warnings when 32-bit support is missing, and attaches per-binary flags for static linking, NX stack, or ISA masking.
- Risks: capability probing is compile-only and may not reflect runtime kernel support; some targets are included in both 32/64 sets only if both compilers work; `-no-pie` handling is workaround-heavy for clang.
- Study notes: `extra-files` macro avoids passing headers as compilation inputs, specifically to keep clang happy.

## `sources/bpf-next/tools/testing/selftests/x86/amx.c`
- Purpose: validates AMX XTILEDATA permission gating, signal-frame sizing/masks, sigaltstack sizing rules, fork inheritance rules, and generic xstate save/restore behavior.
- Important symbols/config: `XFEATURE_MASK_XTILE*`; global `xtiledata`; `stashed_xsave`; SIGILL handler `handle_noperm()` inspects `ucontext` XSAVE buffer; arch_prctl constants `ARCH_GET_XCOMP_*`/`ARCH_REQ_XCOMP_PERM`.
- Dependencies: 64-bit x86, kernel AMX support, `xstate.h` helpers (`alloc_xbuf`, `xsave`, `xrstor`, metadata parsing), `helpers.h`, `arch_prctl`, signal/ucontext machinery.
- Integration role: combines AMX-specific policy tests with shared `test_xstate(XFEATURE_XTILEDATA)` to verify context switching, ptrace, and signal handling once permission is granted.
- Risks: assumes faulting `XRSTOR` instruction length is 3 bytes when advancing `REG_RIP`; signal handler appends to a global buffer and accumulates global error counts; many checks depend on kernel XSAVE layout details.
- Study notes: two orthogonal themes exist here: permission acquisition (`ARCH_REQ_XCOMP_PERM` + altstack size) and state inheritance/non-inheritance (`fork()` plus generic xstate tests).

## `sources/bpf-next/tools/testing/selftests/x86/apx.c`
- Purpose: minimal wrapper to run generic xstate validation for `XFEATURE_APX`.
- Important symbols/config: `test_xstate(XFEATURE_APX)`.
- Dependencies: `xstate.h` implementation and kernel/userspace support for APX xstate exposure.
- Integration role: adds APX into the shared xstate regression framework without APX-specific logic.
- Risks/study notes: all semantics live in `xstate.h`; this file only selects the feature bit.

## `sources/bpf-next/tools/testing/selftests/x86/avx.c`
- Purpose: runs shared xstate tests for AVX/AVX-512 related features.
- Important symbols/config: sequential `test_xstate()` calls for `XFEATURE_YMM`, `XFEATURE_OPMASK`, `XFEATURE_ZMM_Hi256`, `XFEATURE_Hi16_ZMM`.
- Dependencies: `xstate.h`; build flags in the Makefile intentionally disable compiler AVX generation for `avx_64`.
- Integration role: checks kernel handling of increasingly large SIMD xstate components with one small driver program.
- Risks/study notes: assumes `test_xstate()` correctly skips unsupported features; no local assertions beyond invoking that helper.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/Makefile`
- Purpose: registers Python-based x86 bug-mitigation tests with kselftest.
- Important symbols/config: `TEST_PROGS` includes the four ITS-related scripts; `TEST_FILES := common.py` ensures helper distribution.
- Dependencies: `../../lib.mk` and a Python runtime on the target.
- Integration role: packages the bug tests as executable selftests plus a shared support module.
- Risks/study notes: external Python dependencies are deferred to runtime checks inside the scripts.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/common.py`
- Purpose: shared helper library for x86 bug-mitigation tests, covering sysfs/cmdline/cpuinfo checks, kselftest result formatting, ELF section lookup, patch-site decoding, Capstone setup, and drgn runtime-kernel access.
- Important symbols/config: `read_file`, `cmdline_has_*`, `sysfs_has_*`, `basic_checks_sufficient`, `get_section_info`, `get_patch_sites`, `get_instruction_from_vmlinux`, `check_dependencies_or_skip`.
- Dependencies: `ksft` from `../../kselftest`; optional `elftools`, `capstone`, `drgn`.
- Integration role: centralizes both simple mitigation-status logic and the binary-introspection pieces used by ITS alignment scripts.
- Risks: several helpers assume file reads succeed and return strings, but `sysfs_has()`/`cmdline_has()` can mis-handle `None`; `get_patch_sites()` hardcodes little-endian signed 32-bit entries; runtime kernel symbol lookups assume unstripped debug artifacts.
- Study notes: `basic_checks_sufficient()` short-circuits “Not affected”, obvious “Vulnerable”, and cmdline-off cases before deeper inspection.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_indirect_alignment.py`
- Purpose: verifies indirect branch patch sites for the ITS mitigation by comparing `.retpoline_sites` in `vmlinux` against live instructions in `/proc/kcore`.
- Important symbols/config: bug key `indirect_target_selection`; skips if aligned thunks are not enabled or retpolines already cover Spectre v2; uses `__retpoline_sites` and `__x86_indirect_its_thunk_r15` runtime symbols.
- Dependencies: `drgn`, `pyelftools`, `capstone`, debug `vmlinux` under `/usr/lib/debug/lib/modules/$(uname -r)/vmlinux`.
- Integration role: moves beyond sysfs strings to inspect whether each recorded retpoline site ends at a “safe” address boundary or targets a suitable ITS thunk/dynamic thunk.
- Risks: script references `capstone.CS_OP_IMM` without importing `capstone` module directly; optional `os.system('cp ...')` is shell-injection-prone for arbitrary paths; safety test `insn_end & 0x20` is heuristic and instruction-class-specific handling is incomplete (`TODO` for `Jcc.32`).
- Study notes: counts pass/fail/unknown per site, not just global pass/fail; the distinction between `vmlinux_site` and live `kcore` site is key.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_permutations.py`
- Purpose: boots many kernel-command-line permutations under `virtme-ng` to validate ITS sysfs status interactions with `spectre_v2` and `retbleed`.
- Important symbols/config: `input_options` Cartesian product over ITS/retbleed/spectre_v2 modes; `BOOT_CMD` targets the local `arch/x86/boot/bzImage`; `default_kparam` forces panic-on-warning style boot behavior.
- Dependencies: `vng`, local x86 bzImage, `its_sysfs.py`, Python `subprocess`, runtime system capable of nested boot testing.
- Integration role: broad integration test across kernel boot parameters rather than in-process runtime state; logs colored TAP-ish output and stores aggregate text in `logs.txt`.
- Risks: uses `shell=True` with assembled command strings; no escaping for paths/options; assumes bzImage exists relative to script; synchronous `Popen` loop can be slow and produces a side-effect log file in CWD.
- Study notes: this script treats each boot as one kselftest case and relies on `its_sysfs.py` inside the guest/kernel instance to judge mitigation outcome.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_ret_alignment.py`
- Purpose: inspects `.return_sites` and live kernel text to ensure ITS return-thunk patching is correctly aligned or replaced.
- Important symbols/config: runtime symbols `__return_sites` and `its_return_thunk`; safe-site logic again uses `insn_end & 0x20`.
- Dependencies: same debug/runtime stack as the indirect-alignment script: `drgn`, `pyelftools`, `capstone`, debug `vmlinux`.
- Integration role: complementary to indirect-branch inspection, but for return sites; classifies each site as passed, skipped, failed, or unknown.
- Risks: `its_return_thunk` is looked up but never used in decisions; skipped classification is broad (`not ret` and not `jmp`), which may hide unexpected transformations; optional copy-in of `vmlinux` again uses `os.system`.
- Study notes: unlike the indirect test, this script explicitly tracks `tests_skipped`, reflecting that not every `.return_sites` location must decode to a live `ret`.

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_sysfs.py`
- Purpose: validates the sysfs mitigation string for `indirect_target_selection` against cmdline settings, CPU features, and related bug states.
- Important symbols/config: string constants for the four expected mitigation outputs; `check_mitigation()` handles aligned-thunk, retpoline-stuffing, vmexit-only, and vulnerable cases.
- Dependencies: `ksft` and everything imported from `common.py`; sysfs bug files and `/proc/cmdline`.
- Integration role: the lightest-weight ITS test, used directly and by the permutations boot matrix.
- Risks: control flow falls through to `bug_status_unknown()` unless an earlier branch returns; some condition combinations may mark success and then still hit the unknown path if not carefully returned.
- Study notes: `basic_checks_sufficient()` can short-circuit obvious cases before `check_mitigation()` runs.

## `sources/bpf-next/tools/testing/selftests/x86/check_cc.sh`
- Purpose: tiny compile-probe helper to test whether the chosen compiler can build a supplied program with optional flags.
- Important symbols/config: positional args `CC`, `TESTPROG`, remaining flags; prints `1` on success and `0` on failure.
- Dependencies: shell, compiler executable, test source file.
- Integration role: consumed by the x86 Makefile to decide 32-bit, 64-bit, and `-no-pie` availability.
- Risks/study notes: compile-only probe ignores link/runtime correctness beyond producing `/dev/null`; always exits `0`, so callers must parse stdout.

## `sources/bpf-next/tools/testing/selftests/x86/check_initial_reg_state.c`
- Purpose: verifies the initial general-purpose register and flags state at process entry, before libc startup clobbers anything.
- Important symbols/config: custom assembly entrypoint `real_start`; globals `ax..flags`, plus `r8..r15` on x86_64; Makefile links statically with `-ereal_start`.
- Dependencies: linker support for custom entry symbol and static build; architecture-specific inline assembly.
- Integration role: tests kernel `execve` ABI guarantees around zeroed GPRs and `FLAGS == 0x202`.
- Risks: correctness depends heavily on special link flags and avoiding dynamic loader side effects; output only diagnoses register mismatches, not root cause.
- Study notes: `sp` is expected nonzero and serves as a build-sanity check.

## `sources/bpf-next/tools/testing/selftests/x86/clang_helpers_32.S`
- Purpose: provides 32-bit assembly helpers for segment-prefix operations that inline asm support is unreliable for.
- Important symbols/config: exported `dereference_seg_base`, which loads `%fs:(0)` into `%eax`.
- Dependencies: linked into tests like `fsgsbase_restore`.
- Integration role: isolates compiler-specific assembly quirks from the C tests.
- Risks/study notes: single-purpose helper; behavior assumes FS is configured to point at readable user memory.

## `sources/bpf-next/tools/testing/selftests/x86/clang_helpers_64.S`
- Purpose: 64-bit helper assembly for segment-base dereference and a page-aligned syscall test stub.
- Important symbols/config: `dereference_seg_base` reads `%gs:(0)`; `test_page` is a 4 KiB page mostly filled with `0xcc`; `test_syscall_insn` is a single `syscall` placed at the end; assembler asserts exact page length.
- Dependencies: linked into `fsgsbase_restore` and `sysret_rip`-style tests.
- Integration role: enables tests that need precisely placed instructions or unsupported inline-asm constructs.
- Risks/study notes: layout is intentionally brittle; page-size/alignment assumptions are part of the tested ABI.

## `sources/bpf-next/tools/testing/selftests/x86/corrupt_xstate_header.c`
- Purpose: corrupts reserved bytes in the XSTATE header of a signal frame to verify the kernel survives scheduling and signal return.
- Important symbols/config: `xsave_enabled()` CPUID probe; `sigusr1()` mutates `fpregs + 512`; `sigsegv()` only logs.
- Dependencies: XSAVE-enabled kernel/userspace, `helpers.h`, signals, `sched_setaffinity`.
- Integration role: regression test for kernel robustness when userland hands back malformed extended-state metadata.
- Risks: success criterion is weakly observable in-process; comments note kernel warnings are the main failure signal; uses fixed offset assumptions into the signal frame.
- Study notes: forcing fork/same-CPU scheduling is intended to exercise restore paths after the signal corruption.

## `sources/bpf-next/tools/testing/selftests/x86/entry_from_vm86.c`
- Purpose: exercises kernel entry/exit behavior from vm86 mode for faults, traps, sysenter/syscall/int80, STI/POPF corner cases, UMIP emulation, and signal framing.
- Important symbols/config: 16-bit `vmcode` blob with labels for each scenario; `do_test()` decodes `vm86()` return reasons; `do_umip_tests()` inspects memory-side effects of emulated privileged instructions.
- Dependencies: 32-bit build, `vm86()` support in kernel and hardware/config, executable low memory mapping at `0x10000`, `helpers.h`.
- Integration role: covers legacy x86 entry paths that need special-case handling and are easy to regress.
- Risks: heavily architecture- and config-dependent; some cases intentionally accept multiple outcomes (`rettype == -1`); direct signal/ucontext inspection assumes Linux vm86 conventions.
- Study notes: SIGILL/SIGSEGV handlers verify that signal frames reflect normal user mode, not vm86 mode.

## `sources/bpf-next/tools/testing/selftests/x86/fsgsbase.c`
- Purpose: large regression suite for FS/GS base semantics across `arch_prctl`, raw FSGSBASE instructions, context switches, ptrace, LDT/GDT selectors, and multithreading.
- Important symbols/config: fault-based `read_base()` infers FS/GS base without FSGSBASE; `HARD_ZERO` forces selector-zero cases; helper thread plus futex `ftx` coordinate remote-base perturbations; ptrace tests examine `struct user_regs_struct`.
- Dependencies: x86_64, `helpers.h`, `arch_prctl`, `modify_ldt`/`set_thread_area` fallback paths, futexes, ptrace, signals.
- Integration role: validates kernel bookkeeping of selector/base pairs, especially where architectural state and kernel cached state can diverge.
- Risks: many tests depend on CPU-specific quirks noted in comments; some behavior is kernel-version dependent and logged as notes rather than strict failures; signal-based base probing is delicate.
- Study notes: this file mixes ABI validation and historical-regression coverage, so several subtests exist to catch old selector/base desynchronization bugs.

## `sources/bpf-next/tools/testing/selftests/x86/fsgsbase_restore.c`
- Purpose: ensures `PTRACE_GETREGS`/`PTRACE_SETREGS` can round-trip segment state correctly even when redirected tracee code mutates the segment register.
- Important symbols/config: `EXPECTED_VALUE`; `SEG` macro selects `%gs` on x86_64 or `%fs` on i386; `tracee_zap_segment()` intentionally swaps in `SS` selector before stopping again.
- Dependencies: `clang_helpers_32.S`/`clang_helpers_64.S` for `dereference_seg_base`, ptrace, optional `modify_ldt` or `set_thread_area`.
- Integration role: simulates debugger behavior such as GDB’s “call function in inferior” and verifies segment restoration afterward.
- Risks: test coverage degrades to no-op if a usable segment cannot be created; assumes tracer/tracee stop ordering via `SIGSTOP`; only one redirected helper path is exercised.
- Study notes: key regression target is restoring hidden segment-base state, not just visible selector values.

## `sources/bpf-next/tools/testing/selftests/x86/helpers.h`
- Purpose: tiny shared utility header for x86 selftests.
- Important symbols/config: `get_eflags()`, `set_eflags()`, `sethandler()`, `clearhandler()`.
- Dependencies: compiler builtins for EFLAGS access, `sigaction`, `kselftest.h`.
- Integration role: normalizes signal-handler registration and fail-fast behavior across many standalone tests.
- Risks/study notes: helpers call `ksft_exit_fail_msg()` directly on `sigaction` failure, so they are not library-neutral.

## `sources/bpf-next/tools/testing/selftests/x86/ioperm.c`
- Purpose: validates `ioperm(2)` permission granting, revocation, inheritance across fork, copy-on-write bitmap behavior, and privilege checks.
- Important symbols/config: `try_outb()` probes I/O access via `outb` wrapped in SIGSEGV longjmp; `expect_ok`/`expect_gp` assert access outcomes.
- Dependencies: x86 I/O privilege model, `sys/io.h`, root for enabling access, CPU affinity.
- Integration role: user-space ABI/regression test for per-thread I/O bitmap handling in the kernel.
- Risks: uses SIGSEGV as the fault signal assumption for denied port I/O; exits early on first failed expectation rather than continuing broad diagnostics.
- Study notes: one subtle check is that child bitmap changes must not affect the parent after fork.

## `sources/bpf-next/tools/testing/selftests/x86/iopl.c`
- Purpose: tests `iopl(2)` semantics, especially that elevated IOPL does not wrongly enable `CLI/STI`, that `outb` permissions behave correctly across restore/fork, and that privilege transitions are enforced.
- Important symbols/config: `try_cli()`, `try_sti()`, and `try_outb()` classify outcomes as faulted, emulated, or unexpectedly effective.
- Dependencies: x86 privileged-instruction behavior, `sys/io.h`, root privileges to raise IOPL, CPU affinity.
- Integration role: targets kernel emulation/virtualization corner cases, including historical Xen-related behavior.
- Risks: comments already note platform differences (`iopl` unsupported, emulated CLI/STI); some success paths are defined as either fault or NOP, reflecting non-uniform kernel behavior.
- Study notes: the test intentionally combines IOPL and `ioperm` to verify restore paths do not corrupt the I/O bitmap.

## `sources/bpf-next/tools/testing/selftests/x86/lam.c`
- Purpose: broad userspace ABI test for Linear Address Masking, covering pointer dereference, `mmap`, syscalls, `get_user()`, io_uring, inheritance across fork/thread/execve, and PASID/SVA ordering with DSA.
- Important symbols/config: arch_prctl constants `ARCH_*TAG*`; LAM mode `LAM_U57_BITS`; test dispatch via `struct testcases` and bitmask CLI `-t`; `set_lam()`, `get_lam()`, `set_metadata()`, `run_test()`.
- Dependencies: x86_64 LAM-capable CPU/kernel, `arch_prctl`, signals, io_uring syscalls, optional DSA/idxd sysfs, `memfd_create`, `clone`, `mmap`.
- Integration role: central x86 tagged-address regression suite, validating both generic pointer untagging and subsystem-specific adoption.
- Risks: uses raw sysfs `system("echo ...")` for DSA setup; child-thread LAM expectations are encoded in return codes and may be subtle; some skips are represented by magic return `3`; io_uring implementation is minimal and assumes kernel mappings/features.
- Study notes: there are two layers here: generic LAM behavior and PASID/SVA ordering constraints, with the latter effectively acting as an integration test against IOMMU/idxd plumbing.

## `sources/bpf-next/tools/testing/selftests/x86/ldt_gdt.c`
- Purpose: validates user-visible LDT/GDT descriptor installation, attribute decoding, invalidation, inheritance across fork/exec, size limits, and cross-CPU invalidation races.
- Important symbols/config: AR bit macros; `install_valid*()`, `install_invalid()`, `check_valid_segment()`, `check_invalid_segment()` using `lsl`/`lar`; `safe_modify_ldt()`, `test_gdt_invalidation()`.
- Dependencies: `modify_ldt`, optional `set_thread_area`, futex/pthreads for cross-CPU race test, `arch_prctl` on x86_64.
- Integration role: exercises old but still supported x86 segmentation ABIs and kernel housekeeping around descriptor lifetime and selector invalidation.
- Risks: mixes 32-bit-only and 64-bit-conditioned paths; several behaviors are kernel-version dependent; cross-CPU invalidation test is race-sensitive by design.
- Study notes: the exec test specifically checks that LDT state does not survive `execve`, while GDT invalidation probes hidden-base clearing for FS/GS.

## `sources/bpf-next/tools/testing/selftests/x86/mov_ss_trap.c`
- Purpose: stress-tests the odd architectural interaction between watchpoints on `MOV SS` and deferred `#DB` delivery across many subsequent kernel-entry instructions.
- Important symbols/config: child process uses ptrace to install DR0/DR1/DR7 watchpoints; handlers `sigtrap`, `handle_and_return`, `handle_and_longjmp`; inline assembly sequences for `INT3`, `INT $3`, `ICEBP`, `CLI`, faults, `SYSCALL`, `SYSENTER`, `INT $0x80`.
- Dependencies: ptrace debug-register access, signal/ucontext support, x86 instruction semantics, optional `PR_SET_PTRACER_ANY`.
- Integration role: regression coverage for bugs around deferred debug exceptions during sensitive entry paths, including historical CVEs cited in comments.
- Risks: architecture/emulator differences are expected (`ICEBP`, `SYSENTER`, `SYSCALL`); test mainly checks “kernel survives and signals sensibly,” not fine-grained state restoration everywhere.
- Study notes: the watchpoint on `breakpoint_insn` intentionally tests interaction between a pending watchpoint trap and an actual breakpoint trap.

## `sources/bpf-next/tools/testing/selftests/x86/nx_stack.c`
- Purpose: verifies that the userspace stack is non-executable when the binary is linked with `-z noexecstack`.
- Important symbols/config: assembly helpers `make_stack1()`/`make_stack2()` fill the stack with `INT3`; state machine in `sigsegv()` advances through stack-clearing and page-by-page execution probes; `sigtrap()` reports executable-stack failure.
- Dependencies: alternate signal stack, `getrlimit/setrlimit`, executable context manipulation via `ucontext_t`, linker flag injected by the Makefile.
- Integration role: direct ABI/security regression test for NX stack enforcement.
- Risks: depends on signal-handler stack sizing and exact register fields (`RDI`/`RIP` vs `EDI`/`EIP`); assumes `SIGSEGV` for NX faults and `SIGTRAP` for executed `INT3`.
- Study notes: the test overwrites the regular stack completely, so the alternate signal stack is essential to survive and continue scanning.
