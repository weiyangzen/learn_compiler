# Research: sources/bcc/tests/cc/test_usdt_probes.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_usdt_probes.cc`
- Purpose: end-to-end USDT discovery and attachment tests against the test binary itself, a shared library, and optional Ruby runtimes.
- Important symbols/config: uses `FOLLY_SDT`, `FOLLY_SDT_WITH_SEMAPHORE`, `USDT::Context`, C++ `ebpf::USDT`, `attach_usdt`, `attach_usdt_all`, `set_probe_matching_kludge`, and child-process helpers.
- Dependencies: `api/BPF.h`, `usdt.h`, Folly static tracepoint headers, syscall/process APIs, optional Ruby/unshare/readelf tooling, kernel `>=4.20` for semaphore activation test.
- Integration role: validates probe enumeration, metadata (`provider`, `num_locations`, `num_arguments`, `need_enable`), partial-init failure recovery, namespace-aware attachment, and semaphore refcount behavior.
- Risks/study notes: highly environment-dependent; Ruby tests are soft-fail style, and namespace tests require host support plus overlayfs/path quirks.
