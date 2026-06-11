# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-eswin.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-eswin.c`
ESWIN EIC7700 RC-only glue driver that sequences clocks, resets, ELBI control, multi-port PERST handling, runtime PM, and a platform-specific L2/L3 workaround. Key symbols are `eswin_pcie_host_init()`, per-port parsing via `eswin_pcie_parse_port[s]()`, ELBI-based link control (`eswin_pcie_start_link()`), vendor/device ID programming, and `eswin_pcie_pme_turn_off()` which sets `skip_l23_ready`. It integrates as a host-only wrapper around generic RC init/suspend/resume; main risks are the custom child-node topology assumption for `num-lanes`/PERST, destructive cleanup of parsed port state on init failure, and the fact that low-power link handling is explicitly platform-broken and worked around.
