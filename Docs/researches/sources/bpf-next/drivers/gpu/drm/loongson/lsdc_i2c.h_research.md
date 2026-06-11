# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_i2c.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_i2c.h`
Purpose: declarations for the GPIO-I2C wrapper object and channel-creation API. Key symbol is `struct lsdc_i2c`, which stores the Linux adapter, bit-banging callbacks, MMIO register pointers, and pin masks. Integration role: this header lets the main driver and output code reference DDC channels without knowing the bit-banging details.
