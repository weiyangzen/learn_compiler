# Research: sources/bpf-next/drivers/message/fusion/mptdebug.h

Source group: `group-002282-702d2dff452a`
Grouped report: `Docs/researches/groups/group-002282-702d2dff452a_research.md`

## `sources/bpf-next/drivers/message/fusion/mptdebug.h`
- Debugging support header for the Fusion MPT drivers. It centralizes runtime bitmasks, conditional printk wrappers, and optional frame-dump helpers.
- Important symbols/configuration: per-feature debug bits such as `MPT_DEBUG_IOCTL`, `MPT_DEBUG_TM`, `MPT_DEBUG_SAS`, `MPT_DEBUG_MSG_FRAME`; `CONFIG_FUSION_LOGGING` gates whether logging code exists at all; `MPT_DEBUG_VERBOSE` additionally enables the structured dump helpers.
- Key macros/functions: `MPT_CHECK_LOGGING()` is the base gate; convenience wrappers like `dctlprintk`, `dtmprintk`, `dfcprintk`, `dsasprintk` label call sites by subsystem. Verbose dump helpers print raw request/reply words and assume specific frame formats.
- Dependencies: consumers need `MPT_ADAPTER` and its `debug_level` field, so this header is included late from `mptbase.h`. Dump helpers also depend on endian helpers and MPI frame conventions.
- Integration role: all visible drivers use these macros for conditional tracing without paying runtime cost when logging is compiled out.
- Risks/study notes: when logging is disabled, every macro becomes a no-op, so debug-only side effects would be unsafe. The verbose dump helpers trust message length fields and can emit large raw frame dumps, which is useful for firmware bring-up but noisy and potentially sensitive in production logs.
