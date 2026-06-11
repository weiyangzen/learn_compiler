# Research: sources/bpf-next/kernel/trace/trace_printk.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_printk.c`
Purpose: implements `trace_printk()`/`trace_bprintk()` storage, buffering, format export, module-format retention, and instance-specific printk support.

Important symbols/configuration: module format list `trace_bprintk_fmt_list`, global enable switch `trace_printk_enabled`, entry points `__trace_bprintk()`, `__trace_printk()`, `trace_vbprintk()`, `trace_vprintk()`, `trace_array_printk()`, `trace_array_init_printk()`, and format-export seq ops for `printk_formats`. Per-CPU temporary buffering uses `trace_percpu_buffer` with nesting depth 4.

Dependencies: trace ring buffer APIs, module notifiers, seq_file/tracefs, security lockdown, string formatting helpers (`vbin_printf`, `vscnprintf`), and generic tracing globals like `printk_trace`.

Integration role: writes `TRACE_PRINT`, `TRACE_BPUTS`, and `TRACE_BPRINT` records into tracing buffers, exports address-to-format mappings for userspace decoders, retains module format strings across module lifecycle, and enables instance-local tracing printk output without polluting the global buffer.

Risks: explicitly debug-only; `trace_printk_init_buffers()` warns that extra memory means unsafe-for-production behavior. Binary trace-printk decoding is unsafe on boot-mapped buffers, so code falls back to plain text in that case. The temporary per-CPU buffers are lockless but limited by nesting depth.

Study notes: `printk_binsafe()` decides binary-vs-text path; module format addresses are stabilized by copying strings into owned memory; `trace_printk_init_buffers()` also expands trace buffers and may start cmdline recording immediately if called after boot.
