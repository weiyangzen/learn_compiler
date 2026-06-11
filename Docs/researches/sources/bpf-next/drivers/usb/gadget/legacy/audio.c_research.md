# Research: sources/bpf-next/drivers/usb/gadget/legacy/audio.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/audio.c`
- Purpose: legacy USB Audio gadget frontend supporting UAC2, UAC1, or UAC1 legacy variants depending on Kconfig.
- Important symbols/config: many module parameters (`p_chmask`, `p_srate`, `c_srate`, sample sizes, HS interval, legacy file names/buffer sizes); `audio_bind()` copies those into `f_uac*` option structs before adding one configuration.
- Dependencies/integration: uses `"uac2"`, `"uac1"`, or `"uac1_legacy"` function instances; common composite glue handles strings/OTG/options.
- Risks: behavior is heavily compile-time branched, so the active code path depends on `CONFIG_GADGET_UAC1` and `CONFIG_GADGET_UAC1_LEGACY`; module parameters are written straight into option structs with minimal validation visible here.
- Study notes: this is another assembly wrapper rather than protocol logic; all audio transport specifics live in the referenced function implementations.
