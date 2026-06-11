# Research: sources/bpf-next/net/sunrpc/fail.h

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/fail.h`
- Purpose: declaration point for SUNRPC fault-injection attributes.
- Important symbols/config: `struct fail_sunrpc_attr` with booleans `ignore_client_disconnect`, `ignore_server_disconnect`, `ignore_cache_wait`; exported `fail_sunrpc`.
- Dependencies: only active when `CONFIG_FAULT_INJECTION` is enabled.
- Integration role: shared header used by debug/failure-path code to gate test-only behavior.
- Risks: no runtime logic here, but call sites that consult these flags can significantly change timeout/disconnect/cache-wait behavior under test.
- Study notes: this is a narrow support header, not a general configuration interface.
