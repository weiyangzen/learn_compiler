# Research: sources/bpf-next/drivers/media/radio/radio-tea5777.h

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-tea5777.h`
- Purpose: public interface for the TEA5777 helper layer.
- Key symbols/config: `struct radio_tea5777_ops` defines the only transport hooks (`write_reg`, `read_reg`); `struct radio_tea5777` stores band/frequency/audmode state, seek bounds, cached register images, embedded V4L2 objects, and quirk flags like `write_before_read`.
- Dependencies/integration: included by helper users such as `radio-shark2.c`; the helper owns the `video_device`, controls, and common V4L2 behavior around this state.
- Risks/study notes: the header exposes mutable internal state directly, so board drivers are trusted not to violate helper invariants; fixed-size `card` and `bus_info` arrays are part of the helper contract.
