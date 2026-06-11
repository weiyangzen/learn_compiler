# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/setup.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/setup.c`
- Purpose: common TCP-AO selftest harness setup for namespaces, veth wiring, thread coordination, result reporting, and optmem sysctl management.
- Important symbols: `__test_*()` wrappers serialize kselftest output via `ksft_print_lock`; `failed` / `skipped` drive `test_exit()`; destructor registry `test_add_destructor()` plus ELF destructor `test_destructor()` guarantees cleanup and final exit status.
- Namespace flow: `open_netns()`, `unshare_open_netns()`, `switch_ns()`, `switch_save_ns()`, `switch_close_ns()` manage `CLONE_NEWNET`; `init_namespaces()` creates `outside`, `parent`, and `child` netns FDs; `veth_name` is fixed as `"ktst-veth"`.
- Threading/integration: `synchronize_threads()` is a two-stage barrier for multi-threaded peer tests; thread-local `this_ip_addr` / `this_ip_dest` carry per-peer addressing into `peer1` / `peer2`; `__test_init()` validates required kernel configs, seeds RNG, creates namespaces/veth, starts optional peer thread, then runs the main peer function.
- Sysctl handling: `test_get_optmem()` / `test_set_optmem()` abstract `/proc/sys/net/core/optmem_max`, including pre/post-v6.7 namespacing behavior via `is_optmem_namespaced()`, and auto-register restoration through a destructor.
- Risks/study notes: global state is intentionally non-reentrant (`saved_optmem`, namespace FDs, barrier state); comments explicitly warn optmem-changing tests should not run in parallel; `new_pthread_entry()` exits the process if peer function returns, so peers are expected to be terminal.
