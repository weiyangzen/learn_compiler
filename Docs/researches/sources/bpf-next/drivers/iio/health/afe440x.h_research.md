# Research: sources/bpf-next/drivers/iio/health/afe440x.h

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/health/afe440x.h`
Purpose: shared register definitions and IIO/sysfs helper macros for AFE440x-class drivers. Important symbols: register/bitfield constants, `AFE440X_INTENSITY_CHAN`, `AFE440X_CURRENT_CHAN`, `struct afe440x_val_table`, `struct afe440x_attr`, `AFE440X_TABLE_ATTR`, and `AFE440X_ATTR`. Dependencies: IIO channel metadata, sysfs device attributes, and driver-provided `afe440x_show_register()` / `afe440x_store_register()` callbacks. Integration role: lets device-specific drivers declare channels and value-table-backed attributes with minimal boilerplate. Risks/study notes: macros assume the including C file provides specific helper functions and that table formatting fits in `PAGE_SIZE`; the old-style permissions in `__ATTR(..., S_IRUGO | S_IWUSR, ...)` are legacy kernel style.
