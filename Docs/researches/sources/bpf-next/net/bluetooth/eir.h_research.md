# Research: sources/bpf-next/net/bluetooth/eir.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/eir.h`
- Purpose: EIR/AD helper declarations and inline append/parse utilities.
- Important symbols: `eir_precalc_len`, `eir_append_data`, `eir_append_le16`, `eir_skb_put_data`, `eir_get_data`, plus public creators/getters.
- Dependencies: unaligned access helpers, `struct sk_buff`.
- Integration role: Shared low-level encoding/decoding utilities used by Bluetooth advertising/EIR code.
- Risks: Callers must enforce buffer sizing; most inline helpers do raw writes with no bounds checks. `eir_get_data()` stops on malformed/truncated fields silently by returning `NULL`.
- Study notes: `eir_skb_put_data()` includes a `WARN_ON` for oversized field length but still writes into the skb.
