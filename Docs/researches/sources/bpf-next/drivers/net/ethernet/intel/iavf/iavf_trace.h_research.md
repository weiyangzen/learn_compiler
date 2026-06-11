# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_trace.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_trace.h`
- Purpose: tracepoint declarations for common Tx, Rx, and xmit events in the iavf driver.
- Important symbols: `iavf_trace()` and `iavf_trace_enabled()` abstract tracepoint naming; event classes `iavf_tx_template`, `iavf_rx_template`, and `iavf_xmit_template` back concrete events like `iavf_clean_tx_irq`, `iavf_clean_rx_irq`, and `iavf_xmit_frame_ring`.
- Dependencies/configuration: kernel tracepoint infrastructure via `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- Integration role: used in `iavf_txrx.c` to instrument descriptor cleanup and transmit submission without scattering PF/VF-specific tracepoint names.
- Risks: trace payloads deliberately expose raw pointers (`ring`, `desc`, `skb`, `buf`); useful for debugging, but interpretation requires matching live kernel state.
- Study notes: event classes mirror the fast-path function names, so tracing aligns closely with the Tx/Rx state machines.
