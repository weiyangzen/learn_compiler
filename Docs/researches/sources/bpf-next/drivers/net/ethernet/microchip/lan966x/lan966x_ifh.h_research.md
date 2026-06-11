# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ifh.h

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ifh.h`
- Purpose and symbols: defines the 7-word IFH injection/extraction header bit positions and widths, including timestamp, bypass, rewrite command, DSCP/priority metadata, source/destination ports, and protocol-specific fields.
- Integration, risks, study notes: this header is the binary contract for manual CPU-port injection/extraction and FDMA frame wrapping. Study it alongside `lan966x_ifh_set*`/`lan966x_ifh_get*` in `lan966x_main.c`; those helpers are the executable encoding/decoding layer.
