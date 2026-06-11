# Research: sources/bpf-next/sound/pci/ac97/ac97_patch.c

Source group: `group-004234-cf3c3774cd1e`
Grouped report: `Docs/researches/groups/group-004234-cf3c3774cd1e_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_patch.c`
Purpose: vendor- and codec-specific AC'97 patch layer. It augments generic AC'97 mixer/build logic with per-chip controls, default register programming, SPDIF quirks, multichannel jack routing, suspend/resume hooks, and capability flag fixes.

Important symbols/configuration: `patch_build_controls()` is the common control-installer; `reset_tlv()` rewires TLV metadata on existing mixer controls; `ac97_update_bits_page()` is the page-safe vendor-register helper guarded by `page_mutex`. The shared jack/mode helpers (`ac97_surround_jack_mode_*`, `ac97_channel_mode_*`, `is_shared_*`) underpin many codec `update_jacks` callbacks. Each codec family wires behavior through `struct snd_ac97_build_ops` fields such as `build_specific`, `build_spdif`, `build_post_spdif`, `build_3d`, `update_jacks`, `suspend`, and `resume`.

Dependencies: relies on `ac97_local.h`, macros/prototypes from `ac97_patch.h`, ALSA control APIs (`snd_ctl_add`, `snd_ctl_find_id_mixer`, `snd_ctl_make_virtual_master`, follower controls), AC'97 register accessors (`snd_ac97_read`, `snd_ac97_update_bits`, `snd_ac97_write_cache`), and many capability/ID constants from core AC'97 headers.

Integration role: this file is the policy engine for codec initialization. Probe-time code elsewhere selects a `patch_*()` function based on codec ID; that function mutates `ac97->flags`, `caps`, `ext_id`, `rates`, and `build_ops`, then later generic mixer/SPDIF code invokes those build hooks to expose the right controls and program hardware defaults.

Risks: a lot of behavior is encoded as magic register values and subsystem-ID allow/deny lists; mistakes here become board-specific audio routing regressions. Several paths depend on cached register values (`ac97->regs[...]`) matching hardware state. Page-switched vendor registers require careful locking/restoration. There is also a visible likely bug in `patch_ad1986_specific()`: it builds `snd_ac97_ad1986_controls` but passes `ARRAY_SIZE(snd_ac97_ad1985_controls)`, which only stays safe if both arrays remain the same length.

Study notes: the file is organized by vendor family rather than by feature. Good anchor points are `patch_yamaha_*`, `patch_wolfson_*`, `patch_sigmatel_*`, `patch_ad18xx/ad198x`, `patch_alc65x/850`, `patch_cm97xx`, and VIA/ITE/Si3036 tails. For multichannel behavior, trace `channel_mode`/`indep_surround` into each family’s `update_jacks()` implementation.
