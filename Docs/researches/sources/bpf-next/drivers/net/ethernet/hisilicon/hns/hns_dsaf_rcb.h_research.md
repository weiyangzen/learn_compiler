# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.h`
Defines the RCB public interface, ring/common control-block layouts, queue/coalescing limits, and dump/stat sizing constants. Key pieces are `struct ring_pair_cb`, `struct rcb_common_cb`, interrupt flag definitions, descriptor-size encodings, and exported helpers for init/reset/IRQ/coalescing/stats. It depends on the generic HNAE queue/ring abstractions from `hnae.h` plus DSAF device definitions, making it the bridge between generic NIC logic and HNS-specific ring hardware. Integration role: higher layers use these declarations to configure queue depth, poll stats, dump hardware state, and manipulate coalescing. Risk/study note: many numeric limits here are hardware ABI, so mismatches with descriptor/ring code would be difficult to detect at compile time.
