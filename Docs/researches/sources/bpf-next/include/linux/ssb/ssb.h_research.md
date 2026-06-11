# Research: sources/bpf-next/include/linux/ssb/ssb.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb.h`
- Purpose / key symbols / deps: primary Sonics Silicon Backplane bus header. Defines SPROM layout structs, bus/core IDs, `ssb_device`, `ssb_bus_ops`, `ssb_driver`, `ssb_bus`, registration/suspend/power/DMA APIs, and inline MMIO accessors. Depends on core Linux device, PCI, GPIO, DMA, platform, and spinlock facilities plus companion SSB subheaders.
- Integration / risks / study notes: this header is both firmware-description surface (`ssb_sprom`) and runtime bus contract (`ssb_bus`, `ssb_device`, bus ops). Risks are large config- and host-bus-dependent unions/fields, internal-only members mixed with driver-visible ones, and many access patterns requiring `bustype` checks or spinlock protection (`bar_lock`, `gpio_lock`).
