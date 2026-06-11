# Research: sources/bpf-next/tools/testing/selftests/bpf/test_sockmap.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_sockmap.c`
- Purpose: standalone sockmap/sockhash userspace test driver that loads BPF objects, configures cgroup sockops/sockmap programs, sets up TCP sockets, and runs many `sendmsg`/`sendpage`/TLS/data-integrity scenarios.
- Important symbols/config:
  - Global sockets (`s1/s2/c1/c2/p1/p2`), map/prog/link arrays, and many global knobs (`txmsg_*`, `ktls`, `peek_flag`, `skb_use_parser`).
  - `sockmap_options` carries runtime options like verbosity, whitelist/blacklist, data verification, rate, and message geometry.
  - `populate_progs()` opens either `test_sockmap_kern.bpf.o` or `test_sockhash_kern.bpf.o`, records program/map handles by iteration order and fixed map names.
  - `run_options()` attaches parser/verdict/txmsg programs, populates control maps, executes the requested mode, then detaches and zeroes maps.
  - `msg_loop()` and `msg_verify_data()` are the core data path exercisers/validators.
- Dependencies:
  - libbpf map/program/link APIs.
  - `cgroup_helpers.h` for cgroup setup/cleanup.
  - External BPF objects named by `BPF_SOCKMAP_FILENAME` and `BPF_SOCKHASH_FILENAME`.
- Integration role: focused protocol/data-plane validator for sockmap/sockhash behavior outside the generic `test_progs` harness.
- Risks:
  - Extensive global mutable flags make test composition stateful; `test_reset()` is crucial.
  - `populate_progs()` assumes stable program iteration order and map names in the BPF object.
  - Uses `system()` for some command execution patterns indirectly via cgroup helpers and process control; also depends on CAP_NET_ADMIN-like privileges and kernel TLS support.
  - Data verification logic around push/pop/cork overlaps is subtle and easy to break.
- Study notes:
  - Read `test_txmsg_*` families to see how each BPF data-manipulation mode is encoded through side maps.
  - `msg_verify_date_prep()` and `msg_verify_data()` capture the expected transformed byte stream model.
