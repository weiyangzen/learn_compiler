# Research: sources/binutils-gdb/sim/bfin/dv-bfin_trace.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_trace.c`
Implements the Blackfin trace buffer with an extended software depth, circular storage of `{src,dst}` branch pairs, destructive readout through `TBUF`, and optional one/two-level compression. `bfin_trace_queue()` is the key integration point: it is called from CPU-side execution flow, checks `TBUFPWR/TBUFEN/TBUFOVF`, filters some contexts, and can raise `VEC_OVFLOW` through the CEC. Risks are mostly semantic fidelity: the model intentionally extends hardware depth, uses a subtle `mid` state for two-word readback, and is explicitly non-reentrant.
