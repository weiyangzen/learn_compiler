# Research: sources/bpf-next/include/linux/vga_switcheroo.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vga_switcheroo.h`
Purpose: dual-GPU output/power switching framework API. Important symbols: handler/client enums and callback structs, registration functions, DDC lock/unlock, delayed switch processing, PM-domain helpers, CONFIG stubs. Dependencies: fb, PCI, device PM domain. Integration role: coordinates integrated/discrete GPU muxing and associated audio clients on switchable-graphics laptops. Risks: callback contracts differ for GPU vs audio clients; IDs for audio clients piggyback GPU IDs; disabled-config stubs often return success, masking missing functionality. Study notes: handler capability flags advertise whether DDC/AUX can be switched independently, which changes how DRM clients should probe displays.
