## `sources/bpf-next/tools/testing/selftests/kvm/x86/xen_vmcall_test.c`
- Purpose: KVM selftest for x86 Xen/Hyper-V hypercall interception. It validates three guest-side paths: raw `vmcall`, Xen hypercall-page invocation, and Hyper-V hypercall-page invocation.
- Important symbols/config: `HCALL_REGION_GPA`/`HCALL_REGION_SLOT` reserve a 2-page guest region for hypercall stubs; `INPUTVALUE`, `ARGVALUE()`, and `RETVALUE` define the expected Xen HCALL payload/result; MSR constants (`XEN_HYPERCALL_MSR`, `HV_GUEST_OS_ID_MSR`, `HV_HYPERCALL_MSR`) drive guest setup.
- Core flow: `guest_code()` performs a direct `vmcall`, programs Xen and Hyper-V hypercall MSRs with `wrmsr`, then `call`s into the mapped hypercall pages. The host loop waits for `KVM_EXIT_XEN`, validates decoded arguments in `run->xen.u.hcall`, writes back `result`, and resumes until `UCALL_DONE`.
- Dependencies/integration: relies on KVM selftest helpers from `test_util.h`, `kvm_util.h`, `processor.h`, and `hyperv.h`; integrates with KVM capability probing via `kvm_check_cap(KVM_CAP_XEN_HVM)` and `KVM_XEN_HVM_CONFIG`.
- ABI/binary-relevant details: exercises register-based calling convention extraction, CPL/long mode reporting, Hyper-V page alignment handling, and shared `struct kvm_run` exit ABI.
- Risks: the test is architecture- and feature-specific; hard-coded GPA/MSR assumptions make it sensitive to KVM ABI drift; the Hyper-V assertion only checks invalid alignment status, not full Hyper-V semantics.
- Study notes: useful for understanding how KVM surfaces intercepted hypercalls to userspace and how guest register state maps into `KVM_EXIT_XEN_HCALL`.

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xss_msr_test.c`
- Purpose: verifies KVM handling of guest `MSR_IA32_XSS`, especially the currently-supported value space and save/restore-list membership expectations.
- Important symbols/config: `MSR_BITS` drives exhaustive single-bit testing across all 64 bits; `MSR_IA32_XSS` and `X86_FEATURE_XSAVES` gate the feature under test.
- Core flow: create a VM/vCPU, require host XSAVES support, confirm initial XSS is zero, then attempt `_vcpu_set_msr()` for each individual bit. Success is only tolerated if KVM reports the MSR in its save/restore list.
- Dependencies/integration: uses `kvm_util.h`, `vmx.h`, and selftest assertion helpers. It is a pure userspace KVM ioctl test with no guest payload.
- ABI/binary-relevant details: checks KVM’s `KVM_SET_MSRS` return convention where the return value identifies the faulting entry index or `last+1` on success.
- Risks: the test is intentionally future-sensitive; if KVM starts allowing non-zero XSS, the save/restore-list expectation becomes mandatory and may fail until both behaviors are updated together.
- Study notes: small but useful as a template for “unsupported today, maybe supported later” MSR tests.

## `sources/bpf-next/tools/testing/selftests/landlock/Makefile`
- Purpose: build manifest for Landlock selftests and related helper binaries.
- Important symbols/config: `src_test := $(wildcard *_test.c)` auto-discovers test sources; `TEST_GEN_PROGS` builds one binary per `*_test.c` plus `fs_bench`; `TEST_GEN_PROGS_EXTENDED` lists static helper programs (`true`, `sandbox-and-launch`, `wait-pipe`, `wait-pipe-sandbox`).
- Dependencies/integration: includes `../lib.mk`, so it plugs into the kselftest build system. `KHDR_INCLUDES` implies dependency on installed kernel headers.
- Link/build behavior: regular tests get `-lcap -lpthread`; extended helpers get `-static`. The duplicated assignments appear once for short targets and once for `$(OUTPUT)/`-prefixed targets, matching kselftest conventions.
- Risks: wildcard source discovery means filename changes alter the build automatically; static linking for extended programs may fail on environments missing static libs.
- Study notes: `fs_bench` is treated as a generated program, not a test harness case, so benchmark and test binaries share the same build pipeline.

## `sources/bpf-next/tools/testing/selftests/landlock/audit.h`
- Purpose: shared audit-netlink helper layer for Landlock audit tests. It handles socket setup, audit rule management, message matching, and record draining/counting.
- Important symbols/config: `REGEX_LANDLOCK_PREFIX` encodes the expected audit-log prefix and captures the domain ID; `struct audit_filter`, `struct audit_message`, and `struct audit_records` are the main local data structures; `audit_tv_default` vs `audit_tv_dom_drop` distinguish short negative-test timeouts from longer async deallocation waits.
- Core helpers: `audit_send`/`audit_recv` wrap netlink I/O; `audit_request` performs request/reply exchange; `audit_filter_exe` and `audit_filter_drop` install exclusion rules; `audit_match_record` scans incoming records until both type and regex match; `matches_log_domain_allocated/deallocated` are higher-level Landlock-specific matchers.
- Dependencies/integration: depends on Linux audit/netlink UAPI headers plus kselftest helpers. It is consumed directly by `audit_test.c` and assumes CAP_AUDIT_CONTROL-managed setup/teardown outside some helper calls.
- ABI/binary-relevant details: manually builds `struct audit_rule_data` netlink payloads and interprets `NLMSG_ERROR` replies; the filtering logic depends on audit record types such as `AUDIT_LANDLOCK_ACCESS` and `AUDIT_LANDLOCK_DOMAIN`.
- Risks: regex-based matching is brittle against audit log format changes; asynchronous domain deallocation requires careful timeout handling and can still cause flaky ordering/count assertions; comments note that some domain-count assertions are only safe after prior draining/matching.
- Study notes: the file documents several subtle test hygiene issues, especially stale backlog draining in `audit_init()` and filtering strategy changes needed to observe deallocation records.

## `sources/bpf-next/tools/testing/selftests/landlock/audit_test.c`
- Purpose: comprehensive Landlock audit logging test suite covering domain allocation/deallocation logs, thread vs process identity, fork/TSYNC inheritance of logging flags, and exec/subdomain logging behavior.
- Important symbols/config: `matches_log_signal()` defines the signal-denial regex; fixtures `audit`, `audit_flags`, and `audit_exec` manage audit socket/filter lifecycle; fixture variants enumerate `LANDLOCK_RESTRICT_SELF_LOG_*` flag combinations.
- Major test coverage:
  - `layers`: stacks many domains, verifies monotonic domain IDs, max-layer failure, and LIFO deallocation records.
  - `thread`: proves the logged PID is TGID, not TID.
  - `log_subdomains_off_fork`, `log_subdomains_off_tsync`, `tsync_override_log_subdomains_off`: exercise inheritance/override semantics for `LOG_SUBDOMAINS_OFF` with fork and TSYNC.
  - `audit_flags/signal`: matrix test for same-exec/subdomain/new-exec logging flags.
  - `audit_exec/signal_and_open`: cross-exec behavior using helper binary `wait-pipe-sandbox`.
- Dependencies/integration: uses `audit.h` for audit plumbing and `common.h` for capability handling, binary paths, and kselftest harness macros. Requires Landlock syscalls, audit netlink control, threads, pipes, and helper executables from the Makefile.
- ABI/binary-relevant details: validates visible audit-side semantics of `landlock_restrict_self()` flags, including special `ruleset_fd = -1` paths and TSYNC propagation, not just syscall return codes.
- Risks: timing/order sensitivity is high because tests coordinate forked children, threads, pipes, and async audit records; they assume precise audit message wording and helper-binary names; failure cleanup relies on temporary capability elevation.
- Study notes: this is the best entry point for understanding recent Landlock audit semantics because it encodes expected user-visible behavior as end-to-end tests rather than isolated syscall checks.

## `sources/bpf-next/tools/testing/selftests/landlock/base_test.c`
- Purpose: baseline Landlock userspace API tests focused on syscall argument validation, flag semantics, FD behavior, ruleset transfer, and credential propagation.
- Important symbols/config: uses `LANDLOCK_CREATE_RULESET_VERSION`, optional `LANDLOCK_CREATE_RULESET_ERRATA`, `LANDLOCK_RESTRICT_SELF_*` flags, and common access/right structs such as `landlock_ruleset_attr` and `landlock_path_beneath_attr`.
- Major test coverage:
  - syscall validation/order: `inconsistent_attr`, `abi_version`, `errata`, `create_ruleset_checks_ordering`, `add_rule_checks_ordering`, `restrict_self_checks_ordering`
  - FD semantics: `restrict_self_fd`, `restrict_self_fd_logging_flags`, `ruleset_fd_io`
  - cross-process/cred behavior: `ruleset_fd_transfer`, `cred_transfer`
- Dependencies/integration: uses `common.h` for capability dropping and FD passing helpers. It is pure selftest harness code; most tests operate directly on the Landlock UAPI without audit machinery.
- ABI/binary-relevant details: explicitly checks errno contracts (`EINVAL`, `EFAULT`, `E2BIG`, `EBADF`, `EBADFD`, `EPERM`, `ENOMSG`, `EACCES`) and ordering precedence between invalid flags, invalid sizes, invalid FDs, and privilege requirements.
- Risks: some expectations are tightly coupled to exact kernel errno behavior and validation order; ABI-version expectation `ASSERT_EQ(9, ...)` will need updates as upstream Landlock versions increase.
- Study notes: good reference for syscall contract boundaries and for less common paths such as `KEYCTL_SESSION_TO_PARENT` credential transfer and SCM_RIGHTS ruleset-FD handoff.

## `sources/bpf-next/tools/testing/selftests/landlock/common.h`
- Purpose: shared Landlock selftest support utilities for capability management, FD passing, ruleset enforcement, and socket/address setup.
- Important symbols/config: helper binary path constants (`bin_sandbox_and_launch`, `bin_wait_pipe`, `bin_wait_pipe_sandbox`); capability helpers `_init_caps`, `disable_caps`, `drop_caps`, `set_cap`, `clear_cap`, `set_ambient_cap`; IPC helpers `send_fd`/`recv_fd`; networking structs `protocol_variant` and `service_fixture`.
- Dependencies/integration: pulls in libcap, securebits, sockets, wait APIs, kselftest harness macros, and `wrappers.h`. This header underpins both base and audit Landlock tests.
- Integration role: centralizes repeated test patterns such as enforcing `PR_SET_NO_NEW_PRIVS` before `landlock_restrict_self()`, constructing abstract UNIX socket addresses, and temporarily shaping process capabilities for privileged test setup.
- ABI/binary-relevant details: `send_fd`/`recv_fd` exercise SCM_RIGHTS transport; securebits setup (`SECBIT_NOROOT|LOCKED`) ensures tests do not accidentally inherit root privilege shortcuts.
- Risks: capability mutations affect whole-process state and require disciplined fixture scoping; helper binary paths are relative and assume execution from the selftests output directory.
- Study notes: understanding this file reduces noise when reading tests because many seemingly “magic” capability and IPC operations are abstracted here.

## `sources/bpf-next/tools/testing/selftests/landlock/fs_bench.c`
- Purpose: standalone benchmark for costly Landlock filesystem access checks on very deep directory hierarchies.
- Important symbols/config: CLI flags `-L`, `-d`, `-n`; defaults `num_subdirs=10000`, `num_iterations=100000`; benchmarked access is repeated `openat(curr, "file.txt", O_CREAT|O_TRUNC|O_WRONLY)` from the deepest directory.
- Core flow: `build_directory()` optionally creates a ruleset allowing only `LANDLOCK_ACCESS_FS_IOCTL_DEV`, adds one path-beneath rule per nested directory while creating the directory chain, then enforces the ruleset. The main loop performs repeated denied writes; `remove_recursively()` tears the tree down afterward.
- Dependencies/integration: uses Landlock syscalls via `wrappers.h`, `prctl(PR_SET_NO_NEW_PRIVS)`, and standard timing via `times()`/`struct tms`. It is built by the Landlock Makefile but is not a kselftest harness test case.
- ABI/binary-relevant details: requires Landlock ABI `>= 7`; uses `LANDLOCK_ACCESS_FS_IOCTL_DEV`, `WRITE_FILE`, and `MAKE_REG` in the ruleset, but only grants `IOCTL_DEV` on ancestors so the file creation/write attempt should fail with `EACCES`.
- Risks: benchmark correctness depends on running in a writable working directory and on cleanup succeeding after large directory creation; loop counter uses `int i` against `size_t num_iterations`, which is fine for defaults but is a narrowing detail to notice.
- Study notes: the benchmark is specifically shaped to amplify path-walk cost under stacked Landlock checks, not to measure ruleset construction overhead.
