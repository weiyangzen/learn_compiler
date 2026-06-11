# Research: sources/bpf-next/sound/pci/echoaudio/gina24_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/gina24_dsp.c`
- Gina24-specific control/firmware logic for GML-style hardware. It selects DSP firmware by DSP generation, loads PCI ASIC firmware, manages supported clocks and digital modes, and translates sample rates into GML control-register encodings.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`.
- Dependencies: shared GML helpers (`write_control_reg`, `check_asic_status`), ASIC loader `load_asic_generic()`, GML bitmasks, `DEVICE_ID_56361`, and generic DSP infrastructure.
- Integration role: board-specific policy for Gina24, with generic register-write and automute/SPDIF handling delegated to `echoaudio_gml.c`.
- Risks: ADAT mode forbids rates `>= 50000`. `dsp_set_digital_mode()` changes clocking under lock and can force internal 48 kHz, so callers must tolerate implicit rate/clock changes. Device-generation differences also alter supported digital modes (`SPDIF_CDROM` unavailable on 56361).
- Study notes: follow `init_hw() -> load_firmware() -> load_asic()` to understand startup, then `dsp_set_digital_mode()` for runtime topology changes.
