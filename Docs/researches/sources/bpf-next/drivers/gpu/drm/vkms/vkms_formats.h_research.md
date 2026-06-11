# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_formats.h

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_formats.h`
- Purpose: public interface for VKMS format conversion helpers.
- Important symbols: `get_pixel_read_line_function()`, `get_pixel_write_function()`, `get_conversion_matrix_to_argb_u16()`, and KUnit-visible `argb_u16_from_yuv161616()`.
- Integration role: imported by plane setup, composer tests, and any writeback path needing conversion callbacks.
- Study notes: this header exposes the dispatch layer, not the per-format implementations; unsupported-format behavior is intentionally delegated to the `.c` file.
