# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.h`
- Purpose: small public interface for the RCB allocator used by decoder backends and the core driver.
- Important symbols: `enum rcb_axis` selects width vs. height sizing; `struct rcb_size_info { u8 multiplier; enum rcb_axis axis; }` is the variant-provided sizing table.
- Dependencies/integration: consumers pass `struct rkvdec_ctx *`; allocation policy and memory ownership stay hidden in `rkvdec-rcb.c`.
- Risks/study notes: the header exposes count/address/size by integer ID only, so callers must stay synchronized with variant register layouts and `rcb_sizes[]` ordering.
