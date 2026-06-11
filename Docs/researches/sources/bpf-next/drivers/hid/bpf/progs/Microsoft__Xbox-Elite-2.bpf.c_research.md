# Research: sources/bpf-next/drivers/hid/bpf/progs/Microsoft__Xbox-Elite-2.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Microsoft__Xbox-Elite-2.bpf.c`
- Purpose: remaps Bluetooth Xbox Elite 2 paddle bits from the unusable Consumer usage `Assign Selection` into button usages that Linux/SDL can interpret as trigger-happy buttons.
- Important symbols/config: `OFFSET_ASSIGN_SELECTION 211`, `ORIGINAL_RDESC_SIZE 464`, original/fixed descriptor slices `rdesc_assign_selection` and `fixed_rdesc_assign_selection`, plus `_Static_assert`s enforcing replacement size compatibility.
- Dependencies: descriptor-only patch using raw byte blobs; no event rewrite path.
- Integration role: `hid_fix_rdesc` first verifies the expected descriptor subrange exists at the hardcoded offset, then overwrites it with the alternative block that closes the consumer collection and opens a gamepad/button collection; `probe` ensures correct size and pre-patch bytes.
- Risks: tightly bound to one exact descriptor revision and offset; if Microsoft changes any earlier bytes, the replacement will refuse to apply; comments mention desired Linux button numbering but the patch encodes only HID semantics, not userspace behavior directly.
- Study notes: the replacement keeps the overall byte count constant by removing some original fields while inserting a new application collection, which is why the two static arrays are asserted equal in length.
