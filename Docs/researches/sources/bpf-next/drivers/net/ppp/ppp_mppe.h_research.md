# Research: sources/bpf-next/drivers/net/ppp/ppp_mppe.h

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_mppe.h`
Purpose: MPPE/MPPC option-bit definitions and helpers for converting between internal option flags and RFC 3078 CI byte layout.

Important symbols/configuration:
- Option flags: `MPPE_OPT_40`, `MPPE_OPT_128`, `MPPE_OPT_STATEFUL`, plus unsupported markers (`56-bit`, `MPPC`, `D`, `UNKNOWN`).
- CI bit constants: `MPPE_H_BIT`, `MPPE_S_BIT`, `MPPE_L_BIT`, etc.
- `MPPE_OPTS_TO_CI` and `MPPE_CI_TO_OPTS` macros serialize/parse the 4-byte MPPE CI payload.
- `MPPE_PAD` is the advertised per-frame growth budget used by generic PPP TX allocation.

Dependencies:
- Consumed directly by `ppp_mppe.c`; no standalone code.

Integration role:
- Encodes the wire-format contract between CCP negotiation and MPPE state initialization.

Risks:
- Macro-based parsing/encoding uses `u_char *` and side effects; callers must supply properly sized buffers and lvalues.
- The same bit values have different meanings in different bytes, which the comments explicitly warn about.

Study notes:
- This header is small but central for understanding how `mppe_init()` interprets negotiated CCP options.
