# Research: sources/bpf-next/drivers/media/i2c/rdacm21.c

Source group: `group-002148-39a21325b196`
Grouped report: `Docs/researches/groups/group-002148-39a21325b196_research.md`

## `sources/bpf-next/drivers/media/i2c/rdacm21.c`
- Purpose: driver for the IMI RDACM21 GMSL module, built around a MAX9271 serializer, an OV490 ISP, and an OV10640 sensor behind the ISP. It exports one fixed YUYV output stream.
- Important symbols/configuration: `struct rdacm21_device` tracks serializer, dummy I2C client for the OV490 ISP, current fixed `fmt`, firmware-provided address pair, and a cached OV490 page (`last_page`). Access to most OV490 registers is 32-bit paged via `OV490_PAGE_*`; OV10640 ID is checked indirectly through OV490 SCCB slave command registers.
- Dependencies: `max9271` helper API, plain I2C, V4L2 subdev/media APIs, and device properties. Unlike RDACM20, this driver must manage OV490 page switching and host-command/SCCB proxy transactions.
- Integration role: `rdacm21_initialize()` configures the serializer and address translation, releases OV490 reset, waits for OV490 firmware boot, verifies OV490 and OV10640 presence, applies `ov490_regs_wizard[]`, reads output width/height back from OV490 ISP registers, and sets DVP bus width. `s_stream` again only toggles the serializer link.
- Risks: heavily dependent on undocumented OV490 firmware behavior and opaque register sequences. Boot and output-enable polling loops can fail on timing-sensitive hardware. The driver exposes no dynamic mode setting beyond reflecting firmware-reported size. Page-cached register access (`last_page`) assumes no out-of-band writes.
- Study notes: this is effectively a remote ISP driver. The interesting logic is not video format negotiation but the control tunnel: `ov490_set_page()`, `ov490_read_reg()/write_reg()`, and the SCCB-slave sequence used to interrogate the attached OV10640.
