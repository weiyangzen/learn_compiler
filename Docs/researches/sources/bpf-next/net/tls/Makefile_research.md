# Research: sources/bpf-next/net/tls/Makefile

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tls/Makefile`
Build recipe for the TLS subsystem. `obj-$(CONFIG_TLS)` builds `tls.o` from the common software pieces, then conditionally appends `tls_toe.o` and the device-offload pair `tls_device.o` / `tls_device_fallback.o`.

The main configuration implication is that trace support gets `CFLAGS_trace.o := -I$(src)`, and offload files do not exist in the binary unless their Kconfig symbols are enabled. Study note: this file is the quickest confirmation of which source units are mandatory core TLS versus optional offload extensions.
