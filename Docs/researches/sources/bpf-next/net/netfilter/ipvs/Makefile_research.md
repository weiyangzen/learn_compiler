# Research: sources/bpf-next/net/netfilter/ipvs/Makefile

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipvs/Makefile`
- Purpose: maps Kconfig selections to the IPVS core composite object and to optional scheduler/helper modules.
- Important symbols/configuration: `ip_vs-objs` always includes core files like `ip_vs_conn.o`, `ip_vs_core.o`, `ip_vs_ctl.o`, `ip_vs_sched.o`, `ip_vs_xmit.o`, `ip_vs_app.o`, `ip_vs_sync.o`, `ip_vs_est.o`, `ip_vs_proto.o`, `ip_vs_pe.o`; protocol-specific pieces are accumulated in `ip_vs_proto-objs-y`; conntrack extras in `ip_vs-extra_objs-y`.
- Dependencies: object inclusion is driven by `CONFIG_IP_VS_*` symbols from Kconfig; `obj-$(CONFIG_IP_VS)` builds `ip_vs.o`; schedulers/helpers/persistence engines are separate module targets.
- Integration role: confirms that `ip_vs_app.c` and `ip_vs_conn.c` are part of the core IPVS object, while most schedulers/helpers remain individually selectable modules.
- Risks: build composition is conditional, so code paths in core files may compile with or without supporting protocol/helper objects; missing config selections can leave registered hooks unavailable.
- Study notes: `ip_vs_proto-objs-y` being folded into `ip_vs.o` means protocol handlers are not necessarily standalone modules.
