# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas16Gen3.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas16Gen3.bpf.c`
- Purpose: same overall strategy as the Kamvas 13 Gen 3 driver, but adapted for Kamvas 16 Gen 3 vendor-format reports and its larger X-axis encoding/button set.
- Important symbols/config: descriptor sizes (`36/328/200`), the same vendor report subtype constants, `CUSTOM_PAD_REPORT_ID`, firmware ID prefix `HUION_M22d_`, and `last_button_state`.
- Dependencies: same HID-BPF/report-helper stack as the 13 Gen 3 variant; `fixed_rdesc_vendor` differs by defining a 24-bit X axis and 8 pad buttons instead of 7.
- Integration role: `hid_fix_rdesc_huion_kamvas16_gen3` disables unused firmware-mode nodes when vendor mode is detected and always replaces the vendor descriptor; `hid_fix_event_huion_kamvas16_gen3` both inverts Y tilt and physically reshuffles report bytes so the 24-bit X axis becomes contiguous before the kernel parses it, then emits custom pad reports for button/wheel traffic.
- Risks: byte rearrangement in-place is tightly coupled to the observed raw packet layout; simultaneous-button filtering remains heuristic; comments note the format similarity to the Kamvas 13 Gen 3, so divergence in future firmware may silently invalidate assumptions.
- Study notes: button map expands to 8 bits, with button 7 and 8 representing wheel-center buttons; the descriptor advertises physical dimensions derived from documented resolution/LPI and the raw X/Y maxima embedded in the proprietary format.
