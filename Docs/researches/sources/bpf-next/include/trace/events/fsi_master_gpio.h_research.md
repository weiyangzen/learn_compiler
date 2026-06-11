# Research: sources/bpf-next/include/trace/events/fsi_master_gpio.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsi_master_gpio.h`
- Purpose: bit-banged GPIO FSI master tracepoints for raw inbound/outbound bitstreams, clocking zeros, breaks, CRC retries, busy polling, and address command modes.
- Important symbols/config: `fsi_master_gpio_in/out` mask payloads to active bit width; auxiliary events mirror the AST CF transport’s ABS/REL/SAME address and retry semantics.
- Dependencies/integration: tied to `struct fsi_master_gpio`; serves as a very low-level waveform/logical-bit observability layer for the GPIO transport.
- Risks/study notes: `msg & ((1ull<<bits)-1)` is undefined if `bits == 64`, so callers likely constrain bit counts; traces are transport-level and need protocol knowledge to decode. Study together with generic FSI traces to map bitstream activity to logical operations.
