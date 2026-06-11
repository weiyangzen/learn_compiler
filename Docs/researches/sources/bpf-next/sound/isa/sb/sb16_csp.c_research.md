# Research: sources/bpf-next/sound/isa/sb/sb16_csp.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb16_csp.c`
Purpose: implements SB16ASP/AWE32 CSP support: hwdep device, microcode loading, auto-firmware codec loading, CSP runtime control, QSound controls, and `/proc` reporting.

Important symbols/config:
- RIFF/CSP parsing is driven by `riff_header`, `desc_header`, and magic constants like `RIFF_HEADER`, `FUNC_HEADER`, `INIT_HEADER`, `MAIN_HEADER`.
- `snd_sb_csp_new()` creates `SNDRV_HWDEP_IFACE_SB16CSP`, fills `snd_sb_csp` ops (`csp_use`, `csp_autoload`, `csp_start`, etc.), and sets open/ioctl/release handlers.
- User ABI is centered on `SNDRV_SB_CSP_IOCTL_*` in `snd_sb_csp_ioctl()`.
- Firmware-backed autoload uses `MODULE_FIRMWARE(...)` and `snd_sb_csp_firmware_load()` with cached `p->csp_programs[]`.

Dependencies/integration:
- Talks directly to SB DSP/CSP registers via `snd_sbdsp_command`, `snd_sbdsp_get_byte`, mixer helpers, and chip locks.
- Exported entrypoint `snd_sb_csp_new` is consumed by `sb16.c`; runtime hooks are consumed by `sb16_main.c`.
- QSound adds ALSA mixer controls dynamically with `snd_ctl_add`.

Risks/study notes:
- RIFF parser walks user-provided lengths with pointer arithmetic; it validates key headers but is still complex boundary-sensitive code.
- `snd_sb_csp_use()`/`unuse()` implement exclusive access with a plain usage counter; correctness depends on balanced callers.
- Several hardware command values are undocumented magic (`0xfc`, `0xc0`, `0x70`, parameter IDs), so behavior is hardware-knowledge-heavy and brittle.
- QSound state is partially interrupt-updated (`snd_sb_csp_qsound_transfer`), so lock discipline (`q_lock`, `reg_lock`) is important to follow.
