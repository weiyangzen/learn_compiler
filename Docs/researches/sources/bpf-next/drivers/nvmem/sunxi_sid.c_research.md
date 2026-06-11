# Research: sources/bpf-next/drivers/nvmem/sunxi_sid.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/sunxi_sid.c`
Allwinner SID/OTP provider with two access methods: direct MMIO copy and H3-specific register-driven readout because the normal value window is unreliable there. `sunxi_sid_cfg` selects `value_offset`, exposed size, and whether `sun8i_sid_read_by_reg()` should use `SUN8I_SID_PRCTL`/`RDKEY`; probe also seeds the kernel entropy pool with the full SID contents after registration. Study notes: the NVMEM view is read-only OTP with `stride = 4`, and the entropy seeding call ignores the read return value in this file.
