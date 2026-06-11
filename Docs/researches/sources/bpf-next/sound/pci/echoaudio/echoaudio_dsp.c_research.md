# Research: sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.c`
- Core shared DSP/transport layer for Echo PCI cards. It owns low-level register handshakes, DSP firmware download, comm-page synchronization, pipe allocation, transport start/stop, IRQ servicing, and scatter-gather list setup.
- Important symbols: `wait_handshake()`, `send_vector()`, `write_dsp()`, `read_dsp()`, `load_dsp()`, `load_firmware()`, `restore_dsp_settings()`, `set_audio_format()`, `start_transport()/pause_transport()/stop_transport()`, `service_irq()`, `allocate_pipes()/free_pipes()`, `sglist_*()`.
- Dependencies visible here: DSP register accessors (`get_dsp_register`, `set_dsp_register`), firmware helpers (`get_firmware`, `free_firmware`), per-card hooks (`load_asic`, `check_asic_status`, `set_sample_rate`, `set_input_clock`, `set_output_clock`, `set_digital_mode`, `set_professional_spdif`, `set_phantom_power`, `set_vmixer_gain`, `set_input_gain`), comm-page layout from `echoaudio_dsp.h`, and ALSA/kernel primitives (`snd_BUG_ON`, `udelay`, `cond_resched`, barriers, `cpu_to_le*`).
- Integration role: generic code is textually included by card-specific `.c` files, so compile-time feature macros decide which branches exist. Per-card DSP modules provide the policy; this file provides the mechanism.
- Risks: many operations assume strict DSP handshake ordering; missed `clear_handshake()` or wrong vector timing can stall the board. `init_dsp_comm_page()` hard-checks `offsetof(struct comm_page, midi_output)`, showing ABI fragility. `load_dsp()` parses firmware as packed 16-bit sections with no rich validation beyond sentinel checks. `start_transport()` ignores `cyclic_mask` locally, implying the comm-page/DSP protocol, not this function, defines real cyclic behavior.
- Study notes: trace `restore_dsp_settings()` to understand how mixer state is replayed after DSP/ASIC reload. For DMA flow, pair `allocate_pipes()` with `sglist_init()/sglist_add_mapping()` and transport vectors.
