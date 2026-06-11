# Research: sources/bpf-next/tools/testing/selftests/vsock/vmtest.sh

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/vsock/vmtest.sh`
- Purpose: orchestrates virtio-vsock selftests across host, guest VM, and Linux network namespaces, emitting KTAP-compatible results and summary counters.
- Important symbols/config: `TEST_NAMES`/`TEST_DESCS` define the manifest; `USE_SHARED_VM` reuses one boot for basic VM tests; `NS_MODES=("local" "global")` drives namespace-mode coverage; `QEMU_*_PORT_FWD`, `KERNEL_CMDLINE`, `VSOCK_CID`, wait constants, and temp `PIDFILES` control VM lifecycle.
- Dependencies: `vng`, `qemu`, `busybox`, `ssh`, `ss`, `socat`, `nsenter`, `pkill`, `ip netns`, plus built `vsock_test` and `ktap_helpers.sh`.
- Integration role: wraps `vsock_test` and raw `socat` probes, boots VMs with custom QEMU args, sets up namespace inheritance via `/proc/sys/net/vsock/{ns_mode,child_ns_mode}`, and validates absence of new host/guest `Oops` or vsock warnings.
- Risks: heavy reliance on exact userspace tool behavior (`vng` version whitelist, `socat -V` feature strings, `ss` output parsing); many temp files/processes require cleanup correctness; several tests use `eval test_"${name}"`, dynamic SSH heredocs, and timing loops that can flake under slow boot or namespace setup issues.
- Study notes: shared-VM path is optimized for `vm_*` tests, while `ns_*` tests rebuild namespace topology per case; negative tests often assert failure by checking missing payload delivery rather than explicit errno.
