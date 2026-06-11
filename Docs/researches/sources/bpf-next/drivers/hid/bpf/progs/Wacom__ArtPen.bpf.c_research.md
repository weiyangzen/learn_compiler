# Research: sources/bpf-next/drivers/hid/bpf/progs/Wacom__ArtPen.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Wacom__ArtPen.bpf.c`
- Purpose: smooths every-other-event pressure reporting for the Wacom Art Pen on supported devices by interpolating odd frames.
- Important symbols/config: `ART_PEN_ID 0x0804`, supported device table `devices[]`, runtime-selected global `params`, `PEN_REPORT_LEN 64`, and state variables `odd` / `prev_pressure`.
- Dependencies: event-only logic, but `probe` allocates a `hid_bpf_ctx` to read the real device product ID and choose offsets from `devices[]`.
- Integration role: `probe` matches `(pid, rdesc_len)` against known parameter sets and stores the active report layout in global `params`; `artpen_pressure_interpolate` rejects non-matching report IDs or non-Art-Pen tool types, resets on tip-up, and on odd in-contact frames replaces pressure with the mean of current and previous values.
- Risks: `params` is mutable global state populated by probe, so this design assumes one compatible parameter set per loaded program instance; only one device layout is currently listed; interpolation intentionally adds one-event lag on alternating frames.
- Study notes: offset access is abstracted through `get_u8`/`get_u16`, but the logic still assumes byte-aligned fields; the code explicitly guards all offsets against the fixed 64-byte verifier-friendly window.
