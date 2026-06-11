# Research: sources/bpf-next/sound/ppc/daca.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/daca.c`
- Purpose: mixer and I2C programming for DACA-based PowerMac audio.
- Important symbols: `struct pmac_daca` wraps a `pmac_keywest` transport plus left/right volume, deemphasis, and amp state; `daca_init_client()` sets device defaults; `daca_set_volume()` writes both channel volume bytes and deemphasis bit.
- Dependencies: I2C SMBus API, `snd_pmac_keywest_*` transport helpers, ALSA controls, and PowerMac mixer lifetime hooks.
- Integration role: selected by `powermac.c` for `PMAC_DACA`; allocates mixer state, binds to Keywest I2C, exposes three controls, and installs a resume hook.
- Risks: mixer writes are best-effort; some I2C write failures only return `-EINVAL` after logging. The driver requests `i2c-powermac` via `request_module()` and depends on global Keywest transport state.
- Study notes: DACA has playback only in this subset; `chip->can_capture` is disabled in `pmac.c`. Volume maximum is `0x38`, matching control limits.
