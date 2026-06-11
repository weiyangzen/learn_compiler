# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/netns.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/netns.py`
Python wrappers around Linux network namespaces: `NetNS` creates/deletes named namespaces via `ip netns`, and `NetNSEnter` temporarily switches the current thread namespace using `setns()` while saving/restoring the original namespace FD. Dependencies are libc `setns` via `ctypes` and the `ip` helper; integration is ergonomic namespace setup for Python tests and for creating YNL sockets in a target namespace. Risks: destructor-based cleanup is non-deterministic, `setns()` affects only the current thread, and error handling is thin. Study note: `NetNSEnter` is essential when a library opens sockets internally and cannot be namespace-qualified with `ip netns exec`.
