# Research: sources/bpf-next/drivers/media/platform/nuvoton/Kconfig

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nuvoton/Kconfig`
Kconfig entry for the Nuvoton NPCM Video Capture/Encode Engine driver. `VIDEO_NPCM_VCD_ECE` depends on V4L platform/media, `ARCH_NPCM || COMPILE_TEST`, and selects `VIDEOBUF2_DMA_CONTIG`. Integration role: single switch enabling the combined VCD frame-capture plus optional ECE hextile-compression driver. Study note: no separate symbol exists for ECE; runtime enablement is instead determined by DT phandle availability in the C driver.
