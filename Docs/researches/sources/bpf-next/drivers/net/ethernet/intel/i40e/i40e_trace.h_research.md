# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_trace.h

Source group: `group-002489-2ab8b0182385`
Grouped report: `Docs/researches/groups/group-002489-2ab8b0182385_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_trace.h`
- Purpose: declares tracepoints for the i40e driver, covering NAPI polling plus representative Tx/Rx/xmit ring events, and sets up the module-local trace include path.
- Important symbols: the wrapper macros `i40e_trace()` and `i40e_trace_enabled()` abstract tracepoint naming; `TRACE_EVENT(i40e_napi_poll, ...)` records budget, completions, IRQ number, current CPU, queue name, device name, and IRQ affinity mask; event classes `i40e_tx_template`, `i40e_rx_template`, and `i40e_xmit_template` are reused by `DEFINE_EVENT()` instantiations such as `i40e_clean_tx_irq`, `i40e_clean_rx_irq`, and `i40e_xmit_frame_ring`.
- Dependencies: uses the kernel tracepoint framework (`<linux/tracepoint.h>`) and visible driver/kernel types such as `struct napi_struct`, `struct i40e_q_vector`, `struct i40e_ring`, `struct i40e_tx_desc`, `struct i40e_tx_buffer`, `union i40e_16byte_rx_desc`, `struct xdp_buff`, and `struct sk_buff`.
- Integration role: this file defines the runtime observability surface for ring/NAPI behavior and is intended to be included by the driver build so `trace_i40e_*` symbols and the generated trace metadata become available to ftrace/perf/BPF tooling.
- Risks: the comment claims PF/VF sharing, but the visible name macro always resolves to `trace_i40e_*`; if VF builds rely on alternate macro plumbing, that dependency is outside this snippet; tracepoint payloads expose raw pointer values, which are useful for correlation but not semantically stable.
- Study notes: `TRACE_INCLUDE_PATH .`, `TRACE_INCLUDE_FILE i40e_trace`, and the final `#include <trace/define_trace.h>` are the key tracepoint-generation mechanics. The event-class pattern keeps the emitted trace ABI consistent across related events while minimizing boilerplate.
