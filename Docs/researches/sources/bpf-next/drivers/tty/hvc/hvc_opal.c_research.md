# Research: sources/bpf-next/drivers/tty/hvc/hvc_opal.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_opal.c`
- Purpose: PowerNV/OPAL HVC backend supporting raw console mode and HVSI protocol mode.
- Important symbols/configuration: DT match table `hvc_opal_match`, `hv_protocol_t`, per-console `struct hvc_opal_priv`, `hvc_opal_raw_ops` vs `hvc_opal_hvsi_ops`, early boot globals `hvc_opal_boot_priv`/`hvc_opal_boot_termno`.
- Dependencies: OPAL firmware calls (`opal_get_chars`, `opal_put_chars`, `opal_flush_chars`, `opal_event_request`), device tree, platform bus, and reusable HVSI helpers from `hvsi_lib`.
- Integration role: early init wires `udbg_*` and preferred console selection; runtime probe allocates backend state, maps terminal number from DT `reg`, requests IRQ/event source, and creates HVC tty instances.
- Risks and study notes: boot-console state is shared with runtime probe via `hvc_opal_boot_priv`; HVSI path layers IRQ notifier setup with protocol open/close; duplicate terminal numbers are rejected; IRQ sharing is explicitly enabled with `IRQF_SHARED`.
