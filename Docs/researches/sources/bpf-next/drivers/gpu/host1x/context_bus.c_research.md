# Research: sources/bpf-next/drivers/gpu/host1x/context_bus.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/context_bus.c`
Registers the dedicated `host1x-context` bus at `postcore_initcall` time and exports the bus type. Dependencies are just the driver core. Integration role: gives the synthetic context devices from `context.c` a stable bus namespace; risk is minimal, but there is no unregister path because it is expected to live for system lifetime.
