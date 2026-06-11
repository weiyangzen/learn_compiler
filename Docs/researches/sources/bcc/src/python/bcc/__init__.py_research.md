# Research: sources/bcc/src/python/bcc/__init__.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/__init__.py`
- Purpose: main Python front-end for BCC. It exposes the `BPF` class, symbol resolution, probe attachment helpers, perf/ring-buffer polling, trace pipe reading, and compatibility enums/constants.
- Important symbols/configuration: `DEBUG_*` flags control compiler/verifier diagnostics; `PerfType`/`PerfHWConfig`/`PerfSWConfig`/`BPFProgType`/`BPFAttachType`/`XDP*` mirror kernel UAPI values; `_default_probe_limit` and `BCC_PROBE_LIMIT` gate total open probes; `TRACEFS` falls back from `/sys/kernel/debug/tracing` to `/sys/kernel/tracing`.
- Dependencies: heavy `ctypes` calls into `libbcc` via `.libbcc`; map wrappers from `.table`; perf-event struct support from `.perf`; byte coercion and CPU helpers from `.utils`; disassembly from `.disassembler`; USDT plumbing from `.usdt`.
- Integration role: constructs BPF modules from source text/files, prepends generated USDT argument code, lazily materializes tables, autoloads specially named functions (`kprobe__`, `tracepoint__`, `raw_tracepoint__`, `kfunc__`, `lsm__`), and owns cleanup for attached probes, perf events, ring buffers, and module lifetime.
- Risks: extensive global mutable state (`_num_open_probes`, `_sym_caches`, `_bsymcache`) is process-wide; cleanup depends on `atexit` and manual detach ordering; many APIs silently coerce `str` to bytes through deprecation warnings; `/proc/kallsyms`, tracefs/debugfs, and privileged attach operations can fail differently across kernels; loongarch include-path workaround mutates caller-provided `cflags` in place.
- Study notes: key paths are `__init__` -> `bpf_module_create_c_from_string` -> `load_func` -> attach helpers; table decoding relies on JSON type descriptors from `libbcc`; `sym`/`ksym` combine kernel/process symbol caches with optional build-id lookup; `trace_fields` parses raw `trace_pipe` lines and is intentionally tolerant of malformed lines.
