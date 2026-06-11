# Research: sources/bpf-next/net/openvswitch/Makefile

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/Makefile`
Purpose: object composition for the OVS datapath module and optional tunnel vports. Important configuration: `openvswitch-y` includes the core datapath, actions, flow, meter, vport, and trace objects; `conntrack.o` is conditional on `CONFIG_NF_CONNTRACK`; tunnel vports are standalone module objects behind their config symbols. Dependencies/integration: build structure matches the code layering seen here, with `CFLAGS_openvswitch_trace.o = -I$(src)` hinting that tracing code includes generated/local headers from the source dir. Risks/study notes: optional objects materially change runtime capability; when a symbol is missing at runtime, check whether it is a feature gate or a separate loadable object.
