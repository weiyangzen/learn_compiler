# Research: sources/bcc/src/python/bcc/usdt.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/usdt.py`
- Purpose: Python wrapper around libbcc USDT discovery, argument decoding, probe enabling, and uprobe materialization.
- Important symbols/configuration: `USDTException`; `USDTProbeArgument`, `USDTProbeLocation`, `USDTProbe`, `USDT`; `enable_probe()` accepts either `probe` or `provider:probe`; `attach_uprobes()` bridges enabled USDT probes into `BPF.attach_uprobe()`.
- Dependencies: `libbcc` USDT APIs and struct/callback types; `sys` for bail-out helper.
- Integration role: `BPF.__init__()` consumes `usdt_contexts`, prepends generated argument-access code from `bcc_usdt_genargs`, and asks each context to attach its active uprobes after module compilation.
- Risks: lifetime is tied to `__del__`, so deterministic release is not guaranteed; probe enable errors are presented with runtime-language assumptions that may not fit all binaries; `attach_usdt_ignore_pid` can intentionally broaden probe scope from per-process to system-wide mapping.
- Study notes: argument formatting mirrors `cc/usdt_args.cc` semantics; `enumerate_active_probes()` returns raw `(binpath, fn_name, addr, pid)` tuples that the `BPF` wrapper attaches directly.
