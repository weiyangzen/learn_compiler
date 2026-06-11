# Research: sources/bpf-next/include/linux/platform_data/asoc-s3c.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/asoc-s3c.h`
Samsung audio platform-data header covering AC97 bank selection and I2S/PCM/AC97 glue. Important symbols are `samsung_i2s_type` quirk bits (`QUIRK_PRI_6CHAN`, `QUIRK_SUPPORTS_TDM`, `QUIRK_SUPPORTS_IDMA`, etc.) and `s3c_audio_pdata`, which bundles GPIO configuration callback, DMA filter/cookies, and controller type data. Integration risk is quirk explosion: feature bits define controller capabilities that downstream drivers likely trust, so mismatches lead to bad register programming rather than graceful fallback.
