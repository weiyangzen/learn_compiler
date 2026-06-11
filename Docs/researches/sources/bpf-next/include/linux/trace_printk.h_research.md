# Research: sources/bpf-next/include/linux/trace_printk.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/trace_printk.h`
- Purpose: tracing-specific lightweight debug print API for writing formatted strings or constant strings into ftrace buffers.
- Important symbols/configuration: `trace_printk`, `do_trace_printk`, `trace_puts`, `ftrace_vprintk`, tracing enable/disable controls, snapshot helpers, and dump modes. Constant-format strings are stored in `__trace_printk_fmt` sections for binary trace decoding.
- Dependencies: compiler attributes, `_THIS_IP_`, stringification, `CONFIG_TRACING`.
- Integration role: developer-facing instrumentation path for transient debugging, separate from normal printk and wired into tracing infrastructure.
- Risks: intended only for debugging; leaving these in production code consumes extra memory and trace infrastructure. Macro behavior differs for constant vs non-constant strings and for zero-arg vs formatted use.
- Study notes: `trace_printk()` optimizes one-string/no-args cases into `trace_puts()`; disabled-config versions compile away to stubs.
