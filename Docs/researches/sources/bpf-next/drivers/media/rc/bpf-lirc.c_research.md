# Research: sources/bpf-next/drivers/media/rc/bpf-lirc.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/bpf-lirc.c`
- Purpose: rc-core attachment point for `BPF_PROG_TYPE_LIRC_MODE2` programs on raw IR devices.
- Important symbols: helper funcs `bpf_rc_repeat`, `bpf_rc_keydown`, `bpf_rc_pointer_rel`; verifier ops; attach/detach/query functions; `lirc_bpf_run`.
- Dependencies: BPF core APIs, rc-core internals (`rc-core-priv.h`), RCU, and `ir_raw_handler_lock`.
- Integration role: lets eBPF programs consume raw LIRC samples and emit rc-core events or relative pointer motion.
- Risks: only raw IR drivers are eligible; access model is intentionally tiny (`u32` context at offset 0); program arrays are managed manually and depend on lock/RCU discipline.
- Study notes: `trace_printk` is gated by token capability `CAP_PERFMON`; `lirc_bpf_free()` assumes the rc thread is already stopped, which is an important lifetime rule.
