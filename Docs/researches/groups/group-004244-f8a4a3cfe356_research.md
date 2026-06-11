## `sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.c`
- Core shared DSP/transport layer for Echo PCI cards. It owns low-level register handshakes, DSP firmware download, comm-page synchronization, pipe allocation, transport start/stop, IRQ servicing, and scatter-gather list setup.
- Important symbols: `wait_handshake()`, `send_vector()`, `write_dsp()`, `read_dsp()`, `load_dsp()`, `load_firmware()`, `restore_dsp_settings()`, `set_audio_format()`, `start_transport()/pause_transport()/stop_transport()`, `service_irq()`, `allocate_pipes()/free_pipes()`, `sglist_*()`.
- Dependencies visible here: DSP register accessors (`get_dsp_register`, `set_dsp_register`), firmware helpers (`get_firmware`, `free_firmware`), per-card hooks (`load_asic`, `check_asic_status`, `set_sample_rate`, `set_input_clock`, `set_output_clock`, `set_digital_mode`, `set_professional_spdif`, `set_phantom_power`, `set_vmixer_gain`, `set_input_gain`), comm-page layout from `echoaudio_dsp.h`, and ALSA/kernel primitives (`snd_BUG_ON`, `udelay`, `cond_resched`, barriers, `cpu_to_le*`).
- Integration role: generic code is textually included by card-specific `.c` files, so compile-time feature macros decide which branches exist. Per-card DSP modules provide the policy; this file provides the mechanism.
- Risks: many operations assume strict DSP handshake ordering; missed `clear_handshake()` or wrong vector timing can stall the board. `init_dsp_comm_page()` hard-checks `offsetof(struct comm_page, midi_output)`, showing ABI fragility. `load_dsp()` parses firmware as packed 16-bit sections with no rich validation beyond sentinel checks. `start_transport()` ignores `cyclic_mask` locally, implying the comm-page/DSP protocol, not this function, defines real cyclic behavior.
- Study notes: trace `restore_dsp_settings()` to understand how mixer state is replayed after DSP/ASIC reload. For DMA flow, pair `allocate_pipes()` with `sglist_init()/sglist_add_mapping()` and transport vectors.

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.h`
- Shared ABI/config header for Echo DSP communication. It defines family-specific timeouts/features, DSP register offsets/bits, vector/slave commands, clock/control constants, audio format codes, SG entry layout, and the exact `struct comm_page` shared with firmware.
- Important symbols: family selectors (`ECHOGALS_FAMILY`, `ECHO24_FAMILY`, `ECHO3G_FAMILY`, `INDIGO_FAMILY`), register offsets `CHI32_*`, status bits `CHI32_STATUS_*`, vector commands `DSP_VC_*`, audio formats `DSP_AUDIOFORM_*`, control-register bits `GML_*`, `E3G_*`, `MIA_*`, `INDIGO_EXPRESS_*`, and `struct comm_page`.
- Dependencies: compile-time card-family macros must be defined before inclusion; little-endian kernel types are used throughout because DSP-visible memory is LE.
- Integration role: this is the contract between host driver code and DSP firmware. Card-specific DSP files mostly manipulate fields and bitmasks defined here.
- Risks: comments explicitly say `struct comm_page` must not change; field offsets are firmware ABI. Super-interleave encodings and family-specific vector values are easy places for silent incompatibility if a card macro is wrong.
- Study notes: start with `struct comm_page`; almost every runtime path in the Echo driver writes fields here, waits for `handshake`, then issues a `DSP_VC_*` command.

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_gml.c`
- Shared control path for Gina24/Layla24/Mona “GML” style hardware. It handles ASIC status checks, control-register writes, digital-input automute, digital-mode transitions, and S/PDIF professional/consumer formatting.
- Important symbols: `check_asic_status()`, `write_control_reg()`, `set_input_auto_mute()`, `set_digital_mode()`, `set_professional_spdif()`.
- Dependencies: generic DSP helpers from `echoaudio_dsp.c`, GML bit definitions from `echoaudio_dsp.h`, and per-card hook `dsp_set_digital_mode()`. `set_digital_mode()` also depends on monitor/input/output gain setters to repopulate DSP state after ADAT mode changes.
- Integration role: included by GML-family card translation units to centralize shared control-register protocol while letting each board customize clocking and ASIC switching.
- Risks: `set_digital_mode()` requires all pipes closed and may rewrite multiple gain domains under `chip->lock`; failures mid-transition could leave DSP state partially refreshed. `write_control_reg()` only emits when the cached comm-page value changes unless `force` is set, so stale cache would suppress hardware updates.
- Study notes: this file is the best entry point for “mode switch” behavior; compare it with card-local `dsp_set_digital_mode()` implementations to see what is generic vs board-specific.

## `sources/bpf-next/sound/pci/echoaudio/gina20.c`
- Card-definition translation unit for Gina20. It sets card-family feature macros, publishes firmware IDs and PCI IDs, defines PCM hardware capabilities, and composes the final driver by including card DSP code plus generic Echo code.
- Important symbols/config: `ECHOGALS_FAMILY`, `ECHOCARD_HAS_MONITOR`, `ECHOCARD_HAS_INPUT_GAIN`, `ECHOCARD_HAS_DIGITAL_IO`, `ECHOCARD_HAS_EXTERNAL_CLOCK`; `PX_*`/`BX_*` mappings; `card_fw[]`; `snd_echo_ids[]`; `pcm_hardware_skel`.
- Dependencies: ALSA core headers, `echoaudio.h`, included sources `gina20_dsp.c`, `echoaudio_dsp.c`, `echoaudio.c`.
- Integration role: this is the per-board build unit. Macro configuration here determines which generic code paths exist in included files.
- Risks: the driver relies on textual inclusion rather than normal object boundaries; macro mismatch would silently alter compiled behavior. The PCM comment ties `periods_max` to SG page size assumptions.
- Study notes: for this driver family, board `.c` files mostly declare capabilities and include the right shared implementation pieces.

## `sources/bpf-next/sound/pci/echoaudio/gina20_dsp.c`
- Gina20-specific DSP policy layer. It initializes hardware state, declares supported clock sources, implements sample-rate and clock switching, input-gain scaling, and S/PDIF flag updates.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()` no-op, `set_sample_rate()`, `set_input_clock()`, `set_input_gain()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic Echo DSP helpers, Gina/Darla constants (`GD_CLOCK_*`, `GD_SPDIF_STATUS_*`, `GL20_INPUT_GAIN_MAGIC_NUMBER`, `DSP_FLAG_PROFESSIONAL_SPDIF`), and clock-detect bits from `echoaudio_dsp.h`.
- Integration role: supplies the card-specific hooks that generic `echoaudio_dsp.c` calls during firmware load, mixer restore, and control handling.
- Risks: `set_input_clock()` calls `send_vector()` without checking its return value. Gina20 encodes input gain with a hardware magic offset, so wrong scaling would distort user-visible mixer semantics. Sample-rate changes reuse cached `clock_state`/`spdif_status`, so state desync would suppress needed updates.
- Study notes: contrast with Gina24 to see the split between simpler “flags + gd_clock_state” hardware and later control-register-based designs.

## `sources/bpf-next/sound/pci/echoaudio/gina24.c`
- Card-definition unit for Gina24. It advertises ASIC presence, nominal-level support, digital mode switching, ADAT support, stereo big-endian 32-bit capability, and firmware variants for both 56301 and 56361 DSPs.
- Important symbols/config: `ECHOCARD_HAS_ASIC`, `ECHOCARD_HAS_INPUT_NOMINAL_LEVEL`, `ECHOCARD_HAS_OUTPUT_NOMINAL_LEVEL`, `ECHOCARD_HAS_DIGITAL_IN_AUTOMUTE`, `ECHOCARD_HAS_DIGITAL_MODE_SWITCH`, `ECHOCARD_HAS_ADAT 6`; firmware IDs `FW_*`; `snd_echo_ids[]`; `pcm_hardware_skel`.
- Dependencies: includes `gina24_dsp.c`, `echoaudio_dsp.c`, `echoaudio_gml.c`, `echoaudio.c`.
- Integration role: defines the compile-time feature surface and firmware inventory for Gina24 variants.
- Risks: multiple DSP/ASIC firmware permutations mean board identification must be correct; wrong `device_id` picks wrong firmware and wrong supported digital modes.
- Study notes: use this file to map PCI IDs to firmware choices before reading `gina24_dsp.c`.

## `sources/bpf-next/sound/pci/echoaudio/gina24_dsp.c`
- Gina24-specific control/firmware logic for GML-style hardware. It selects DSP firmware by DSP generation, loads PCI ASIC firmware, manages supported clocks and digital modes, and translates sample rates into GML control-register encodings.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`.
- Dependencies: shared GML helpers (`write_control_reg`, `check_asic_status`), ASIC loader `load_asic_generic()`, GML bitmasks, `DEVICE_ID_56361`, and generic DSP infrastructure.
- Integration role: board-specific policy for Gina24, with generic register-write and automute/SPDIF handling delegated to `echoaudio_gml.c`.
- Risks: ADAT mode forbids rates `>= 50000`. `dsp_set_digital_mode()` changes clocking under lock and can force internal 48 kHz, so callers must tolerate implicit rate/clock changes. Device-generation differences also alter supported digital modes (`SPDIF_CDROM` unavailable on 56361).
- Study notes: follow `init_hw() -> load_firmware() -> load_asic()` to understand startup, then `dsp_set_digital_mode()` for runtime topology changes.

## `sources/bpf-next/sound/pci/echoaudio/indigo.c`
- Card-definition unit for Indigo output-only cards with vmixer support.
- Important symbols/config: `INDIGO_FAMILY`, `ECHOCARD_HAS_SUPER_INTERLEAVE`, `ECHOCARD_HAS_VMIXER`, `ECHOCARD_HAS_STEREO_BIG_ENDIAN32`; `PX_*`/`BX_*`; loader + DSP firmware IDs; PCM capability limits up to 8 channels and 96 kHz.
- Dependencies: includes `indigo_dsp.c`, shared Echo DSP core, and `echoaudio.c`.
- Integration role: chooses the Indigo-specific hooks and exposes firmware requirements.
- Risks: like other Echo cards, behavior is compile-time composed; changing macros here changes generic code shape.
- Study notes: compare with `indigodj.c` and `indigoio.c`; those files differ mostly in bus counts and included DSP helpers.

## `sources/bpf-next/sound/pci/echoaudio/indigo_dsp.c`
- Indigo-specific DSP hooks for a no-ASIC, internal-clock-only, vmixer-enabled card.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()` no-op, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: MIA-style control-register constants (`MIA_*`), generic handshake/vector helpers, and vmixer fields in `struct comm_page`.
- Integration role: minimal board policy for sample-rate selection and software-controlled output routing.
- Risks: `set_sample_rate()` only updates hardware when the control register changes; callers expecting comm-page `sample_rate` updates on repeated writes will not get them. No explicit rate validation beyond a fixed switch.
- Study notes: the vmixer implementation pattern here is reused nearly verbatim in several Indigo/Mia variants.

## `sources/bpf-next/sound/pci/echoaudio/indigo_express_dsp.c`
- Shared helper block for Indigo Express-era variants (`DJx`, `IOx`). It adds 64 kHz support and uses `INDIGO_EXPRESS_*` clock encodings instead of `MIA_*`.
- Important symbols: `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`, `detect_input_clocks()`, `load_asic()` no-op.
- Dependencies: generic Echo DSP handshake/vector flow and Indigo Express constants from `echoaudio_dsp.h`.
- Integration role: textually included after a tiny card-local file, providing the substantial DSP implementation for x-suffixed Indigo cards.
- Risks: unlike `indigoio_dsp.c`, this sample-rate path does not write `comm_page->sample_rate`; only control-register state and `chip->sample_rate` are updated. If other code depends on the comm-page mirror, behavior could diverge.
- Study notes: useful example of code reuse by inclusion within this driver family.

## `sources/bpf-next/sound/pci/echoaudio/indigodj.c`
- Card-definition unit for Indigo DJ, exposing a 4-output vmixer-capable playback-only variant.
- Important symbols/config: 4 output busses, Indigo-family feature macros, firmware table, PCI ID `0x00B0`, PCM `channels_max = 4`.
- Dependencies: includes `indigodj_dsp.c`, shared Echo DSP code, and `echoaudio.c`.
- Integration role: binds Indigo DJ hardware identity to the shared implementation pattern.
- Risks: same inclusion/macro coupling as the other Echo board translation units.
- Study notes: mostly identical to `indigo.c` except bus counts and firmware name.

## `sources/bpf-next/sound/pci/echoaudio/indigodj_dsp.c`
- Indigo DJ-specific DSP hooks; functionally almost identical to `indigo_dsp.c` but sized for the DJ card.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: generic Echo DSP helpers and `MIA_*` control-register constants.
- Integration role: supplies card hooks with DJ-specific device/subdevice validation and firmware ID.
- Risks: duplicated logic across Indigo-family files means bug fixes likely need synchronized edits in several places.
- Study notes: worth diffing against `indigo_dsp.c` to separate true hardware differences from copy-paste reuse.

## `sources/bpf-next/sound/pci/echoaudio/indigodjx.c`
- Card-definition unit for Indigo DJx. It uses the newer Indigo Express helper and exposes 64 kHz in PCM rates.
- Important symbols/config: firmware `indigo_djx_dsp.fw`, PCI ID `0x00E0`, `channels_max = 4`, includes both `indigodjx_dsp.c` and `indigo_express_dsp.c`.
- Dependencies: same ALSA/Echo headers as sibling cards.
- Integration role: thin board wrapper that combines a tiny local init file with the shared Express DSP implementation.
- Risks: correctness depends on the include order; `indigodjx_dsp.c` only declares/inits, while `indigo_express_dsp.c` provides the rest.
- Study notes: this file shows the project’s “compose by multiple includes” pattern most clearly.

## `sources/bpf-next/sound/pci/echoaudio/indigodjx_dsp.c`
- Minimal Indigo DJx-local layer. It only validates the subdevice, initializes common comm-page state, selects firmware, and sets mixer defaults.
- Important symbols: `init_hw()`, `set_mixer_defaults()`.
- Dependencies: relies on `indigo_express_dsp.c` for sample-rate/vmixer/clock hooks and on generic Echo DSP code for firmware loading.
- Integration role: card-identity shim for the shared Indigo Express implementation.
- Risks: by itself it is incomplete; reading it without the include stack is misleading.
- Study notes: treat this file and `indigo_express_dsp.c` as one logical implementation unit.

## `sources/bpf-next/sound/pci/echoaudio/indigoio.c`
- Card-definition unit for Indigo IO, a monitor- and vmixer-capable variant with both output and input busses.
- Important symbols/config: `ECHOCARD_HAS_MONITOR`, vmixer support, 2 analog outputs + 2 analog inputs, firmware `indigo_io_dsp.fw`, PCI ID `0x00A0`.
- Dependencies: includes `indigoio_dsp.c`, shared Echo DSP code, and `echoaudio.c`.
- Integration role: configures the generic code for Indigo IO topology.
- Risks: same macro/inclusion coupling; topology constants must stay aligned with DSP expectations.
- Study notes: compare against `indigoio_dsp.c` to see that this variant uses direct `sample_rate` writes rather than `MIA_*` control register selection.

## `sources/bpf-next/sound/pci/echoaudio/indigoio_dsp.c`
- Indigo IO-specific DSP hooks for a no-ASIC, internal-clock-only card with monitor and vmixer support.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: generic Echo handshake/vector helpers and `struct comm_page` fields. Unlike other Indigo variants, `set_sample_rate()` only writes `comm_page->sample_rate` and sends `DSP_VC_UPDATE_CLOCKS`.
- Integration role: tailored implementation for the IO firmware protocol.
- Risks: there is no local validation of supported sample rates; enforcement must come from PCM constraints elsewhere. Any mismatch between host-advertised rates and firmware-supported rates would surface late.
- Study notes: this file is simpler than the MIA-style Indigo variants because rate selection is delegated entirely to firmware.

## `sources/bpf-next/sound/pci/echoaudio/indigoiox.c`
- Card-definition unit for Indigo IOx, the newer Express-style Indigo IO variant.
- Important symbols/config: firmware `indigo_iox_dsp.fw`, PCI ID `0x00D0`, monitor + vmixer features, PCM rates include 64 kHz.
- Dependencies: includes `indigoiox_dsp.c`, `indigo_express_dsp.c`, shared Echo DSP code, `echoaudio.c`.
- Integration role: board wrapper selecting the shared Express DSP implementation for IOx hardware.
- Risks: same include-order sensitivity as `indigodjx.c`.
- Study notes: topology matches `indigoio.c`; runtime behavior differences live in the Express helper.

## `sources/bpf-next/sound/pci/echoaudio/indigoiox_dsp.c`
- Minimal IOx-local layer for subdevice validation, comm-page init, firmware selection, and default mixer setup.
- Important symbols: `init_hw()`, `set_mixer_defaults()`.
- Dependencies: depends on `indigo_express_dsp.c` for actual sample-rate/vmixer/clock functions.
- Integration role: identity shim for the shared Express implementation.
- Risks: incomplete in isolation; all interesting runtime behavior is elsewhere.
- Study notes: another example of this driver family separating “board ID + firmware name” from “common DSP control code.”

## `sources/bpf-next/sound/pci/echoaudio/layla20.c`
- Card-definition unit for Layla20. It enables ASIC, monitor, input gain, output nominal level, external/output clock switching, MIDI, and continuous-rate PCM exposure up to 50 kHz.
- Important symbols/config: `ECHOCARD_HAS_ASIC`, `ECHOCARD_HAS_OUTPUT_CLOCK_SWITCH`, `ECHOCARD_HAS_MIDI`; firmware IDs `FW_LAYLA20_DSP`/`FW_LAYLA20_ASIC`; PCI IDs; PCM rates include `SNDRV_PCM_RATE_CONTINUOUS`.
- Dependencies: includes `layla20_dsp.c`, generic Echo DSP code, `echoaudio.c`, and `midi.c`.
- Integration role: selects the older Layla20-specific DSP/MIDI stack.
- Risks: continuous-rate exposure depends on DSP support, SG limits, and clock-mode rules enforced in the card DSP file.
- Study notes: this is the Echo board in this subset where the MIDI helper is definitely part of the composed translation unit.

## `sources/bpf-next/sound/pci/echoaudio/layla20_dsp.c`
- Layla20-specific DSP layer with external ASIC support, multiple input/output clock sources, MIDI-capable hardware init, continuous sample-rate setting, input gain scaling, and S/PDIF flag control.
- Important symbols: `init_hw()`, `detect_input_clocks()`, `check_asic_status()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `set_output_clock()`, `set_input_gain()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic DSP primitives, Layla20 clock constants, ASIC loader, `midi.c` via `has_midi`, and flags/constants from `echoaudio_dsp.h`.
- Integration role: board-specific policy for the generic DSP engine, especially around external-box ASIC handling.
- Risks: `check_asic_status()` uses a “3 successes out of 5” heuristic because hardware is flaky; this encodes known nondeterminism. `set_input_clock()` and `set_sample_rate()` call `send_vector()` without checking the return value in some paths.
- Study notes: this file documents the older clock model well; compare its `input_clock` and `output_clock` handling with GML cards’ control-register approach.

## `sources/bpf-next/sound/pci/echoaudio/layla24.c`
- Card-definition unit for Layla24. It exposes ASIC, monitor, nominal-level, digital mode, ADAT, MIDI, and 32-pipe topology for a larger external-box card.
- Important symbols/config: multiple ASIC firmware blobs (`FW_LAYLA24_*`), `ECHOCARD_HAS_MIDI`, `PX_NUM/BX_NUM = 32`, PCM rates `8000..96000` with `rate_max = 100000`.
- Dependencies: includes `layla24_dsp.c`, shared Echo DSP and GML code, `echoaudio.c`, and `midi.c`.
- Integration role: build wrapper for the most complex Echo24 card in this subset.
- Risks: multiple ASIC images plus external hardware make startup/mode-switch logic fragile; note the generous `rate_max` vs standard named rates.
- Study notes: pair with `layla24_dsp.c`; most complexity lives there.

## `sources/bpf-next/sound/pci/echoaudio/layla24_dsp.c`
- Layla24-specific DSP/ASIC logic. It loads both PCI-card and external-box ASICs, supports standard and continuous sample rates, handles word/SPDIF/ADAT input clocks, and switches external ASICs when digital mode changes.
- Important symbols: `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `switch_asic()`, `dsp_set_digital_mode()`, alongside the usual `init_hw()` and clock-detect helpers.
- Dependencies: shared GML helpers, `load_asic_generic()`, `LAYLA24_MAGIC_NUMBER`, `LAYLA24_CONTINUOUS_CLOCK`, GML control bits, and kernel allocation helpers (`kmemdup`, `kfree`) during ASIC switching.
- Integration role: encapsulates the unusual Layla24 external-box behavior that generic GML code cannot know.
- Risks: `switch_asic()` temporarily mutes and copies the monitor map across ASIC reloads; failure handling restores monitors, but any overlooked DSP state outside that buffer may still be lost. Continuous-rate mode writes frequency-reg semantics into `comm_page->sample_rate` and later overwrites it with the nominal rate, which is subtle.
- Study notes: this is the richest example of Echo runtime reconfiguration. Follow `dsp_set_digital_mode()` and `switch_asic()` carefully.

## `sources/bpf-next/sound/pci/echoaudio/mia.c`
- Card-definition unit for Mia. It enables monitor, nominal levels, vmixer, digital I/O, MIDI on some revisions, and line-out gain support.
- Important symbols/config: `ECHOCARD_HAS_VMIXER`, `ECHOCARD_HAS_LINE_OUT_GAIN`, `MIA_MIDI_REV` gating in the DSP file, firmware `mia_dsp.fw`, PCI IDs for rev 0/1.
- Dependencies: includes `mia_dsp.c`, shared Echo DSP code, `echoaudio.c`, and `midi.c`.
- Integration role: configures a no-ASIC Echo24-family card with optional MIDI.
- Risks: MIDI capability depends on subdevice low nibble, not just the main PCI ID.
- Study notes: compare with Indigo; they share MIA-style clock constants but Mia also exposes digital input clocking and MIDI.

## `sources/bpf-next/sound/pci/echoaudio/mia_dsp.c`
- Mia-specific DSP hooks. It initializes optional MIDI support, supports internal/S/PDIF input clocks, handles vmixer routing, updates flags, and toggles professional S/PDIF mode.
- Important symbols: `init_hw()`, `detect_input_clocks()`, `set_sample_rate()`, `set_input_clock()`, `set_vmixer_gain()`, `update_vmixer_level()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic Echo DSP helpers, `MIA_*` control constants, SPDIF detect bits, and MIDI flag constants.
- Integration role: board policy layer for the shared Echo core.
- Risks: `set_sample_rate()` folds clock source into the control register; changing `input_clock` rewrites the whole rate state. Rate validation is a fixed switch and will reject anything outside listed values even though `mia.c` advertises `rate_min = 8000`.
- Study notes: the visible `rate_min = 8000` vs accepted rates starting at 32000 is an important discrepancy to verify elsewhere in the full driver stack.

## `sources/bpf-next/sound/pci/echoaudio/midi.c`
- Shared low-level/rawmidi implementation for Echo cards with MIDI. It toggles MIDI input via DSP flags, writes MIDI output into the comm page, parses MIDI time-code timestamp insertions, services MIDI IRQ data, and wires ALSA rawmidi callbacks.
- Important symbols: `enable_midi_input()`, `write_midi()`, `mtc_process_data()`, `midi_service_irq()`, `snd_echo_midi_*` open/close/trigger helpers, `snd_echo_midi_create()`.
- Dependencies: generic Echo DSP handshake/vector functions, MIDI-related comm-page fields, ALSA rawmidi API, kernel timers, and `chip->lock`.
- Integration role: included only by MIDI-capable board units; `service_irq()` in `echoaudio_dsp.c` calls `midi_service_irq()` when enabled.
- Risks: output flow is timer-polled rather than interrupt-driven and uses heuristic resend delays when the DSP FIFO is full. `write_midi()` returns `0` when HF4 is not set, which is not an error but requires caller retry logic. MTC timestamp bytes are stripped by a small state machine; parser bugs would corrupt the MIDI stream.
- Study notes: the timer callback `snd_echo_midi_output_write()` is the key runtime path; read it together with `write_midi()`.

## `sources/bpf-next/sound/pci/echoaudio/mona.c`
- Card-definition unit for Mona. It enables ASIC, monitor, digital mode switching, ADAT, and multiple DSP/ASIC firmware combinations for 56301 vs 56361 boards.
- Important symbols/config: firmware IDs `FW_MONA_*`, PCI IDs across revisions 0-2 and both DSP generations, PCM capabilities up to 8 channels / 96 kHz.
- Dependencies: includes `mona_dsp.c`, shared Echo DSP core, shared GML code, and `echoaudio.c`.
- Integration role: selects the Mona-specific policy implementation and firmware inventory.
- Risks: startup depends on correct pairing of DSP generation with matching PCI-card ASIC image and shared external-box ASIC.
- Study notes: Mona is the GML-family card with ASIC switching tied to double-speed operation; that logic lives in `mona_dsp.c`.

## `sources/bpf-next/sound/pci/echoaudio/mona_dsp.c`
- Mona-specific DSP/ASIC policy. It chooses DSP firmware by generation, loads both PCI and external ASICs, switches PCI ASICs when rate/clock domain changes, and handles digital mode and input clock transitions.
- Important symbols: `load_asic()`, `switch_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`, plus standard init/default/clock-detect helpers.
- Dependencies: shared GML helpers, generic DSP routines, Mona firmware IDs, and GML control bits.
- Integration role: the board-specific layer that adds Mona’s ASIC-per-speed behavior on top of shared GML control-register logic.
- Risks: `set_sample_rate()` and `set_input_clock()` temporarily drop `chip->lock` around ASIC loads, so callers must assume hardware state can change during those windows. ADAT mode rejects S/PDIF clocking and can force 48 kHz reconfiguration.
- Study notes: compare `switch_asic()` here with Layla24’s `switch_asic()`; both reload ASICs dynamically, but the trigger conditions differ.

## `sources/bpf-next/sound/pci/emu10k1/Makefile`
- Build manifest for ALSA EMU10K1-family modules.
- Important symbols/config: `snd-emu10k1-y` core object list, conditional `snd-emu10k1-$(CONFIG_SND_PROC_FS) += emuproc.o`, separate synth object set `snd-emu10k1-synth-y`, and top-level module mappings for `CONFIG_SND_EMU10K1`, `CONFIG_SND_EMU10K1_SEQ`, and `CONFIG_SND_EMU10K1X`.
- Dependencies: Kbuild config options determine whether procfs support and sequencer synth support are linked.
- Integration role: documents module boundaries that are otherwise less obvious from the source set.
- Risks: synth support is a separate module/object aggregation; users of sequencer functionality depend on `CONFIG_SND_EMU10K1_SEQ`.
- Study notes: useful map before reading `emu10k1.c` and synth-related files.

## `sources/bpf-next/sound/pci/emu10k1/emu10k1.c`
- PCI driver front-end for EMU10K1/Audigy/Audigy2 family cards. It exposes module parameters, enumerates supported PCI device IDs, probes cards, builds ALSA PCM/mixer/MIDI/FX/timer devices, optionally sets up the sequencer synth, and provides suspend/resume hooks.
- Important symbols: module params (`index`, `id`, `enable`, `extin`, `extout`, `seq_ports`, `max_synth_voices`, `max_buffer_size`, `enable_ir`, `subsystem`), `snd_emu10k1_ids[]`, `snd_card_emu10k1_probe()`, PM callbacks, `emu10k1_driver`.
- Dependencies: `snd_emu10k1_create()` and a long list of subsystem constructors from other EMU files, conditional sequencer support via `ENABLE_SYNTH`, PCI/ALSA core APIs.
- Integration role: top-level entry point that turns chip creation into a full ALSA card with optional synth and P16V support.
- Risks: probe sequencing is long and stateful; any constructor failure aborts card creation. `max_buffer_size` is clamped but interpreted in MB, so misconfiguration can be expensive. Card index handling uses a static `dev` counter.
- Study notes: this file is best read after `emu10k1_main.c`, which implements `snd_emu10k1_create()` and most hardware bring-up.

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_callback.c`
- WaveTable synth voice-management backend for EMU10K1. It implements the `snd_emux_operators` callbacks for voice allocation, start/trigger/release/terminate/free, register updates, and pitch/LFO computations.
- Important symbols: `emu10k1_ops`, `snd_emu10k1_ops_setup()`, `snd_emu10k1_synth_get_voice()`, `lookup_voices()`, `get_voice()`, `start_voice()`, `trigger_voice()`, `release_voice()`, `terminate_voice()`, `free_voice()`, `make_fmmod()`, `make_fm2frq2()`.
- Dependencies: EMU synth core types (`snd_emux`, `snd_emux_voice`), EMU register write helpers, sample memory blocks, and MIDI controller state.
- Integration role: translates generic `snd_emux` synth events into EMU hardware voice programming.
- Risks: heavy reliance on voice state bookkeeping and on-chip register semantics. `start_voice()` mutates sample address fields after mapping memory, so bad mapping or reuse semantics would break playback. Some comments explicitly note broken edge cases in synth handling.
- Study notes: `lookup_voices()` encodes voice-stealing policy; `start_voice()` shows the full hardware register programming sequence.

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_main.c`
- Main hardware-control implementation for EMU10K1/Audigy/E-MU variants. It initializes/shuts down voices and DSP state, handles special board families (ECARD, cardbus, E-MU 1010/Hana), manages firmware loading for E-MU FPGA devices, detects IOMMU quirks, allocates DMA/page-table resources, and creates the chip instance.
- Important symbols: `snd_emu10k1_init()`, `snd_emu10k1_audio_enable()`, `snd_emu10k1_done()`, ECARD helpers (`snd_emu10k1_ecard_*`), cardbus init, E-MU 1010 firmware/event helpers, `snd_emu10k1_detect_iommu()`, `snd_emu10k1_create()`, huge `emu_chip_details[]`, and PM save/restore helpers under `CONFIG_PM_SLEEP`.
- Dependencies: PCI/DMA APIs, firmware loader, many EMU submodules (`p16v.h`, `tina2.h`, `p17v.h`), FPGA helper functions, snd-util memory manager, and register I/O helpers.
- Integration role: this is the real backend behind `snd_emu10k1_create()` called from `emu10k1.c`; it centralizes hardware diversity and lifecycle management.
- Risks: very hardware-specific and stateful. The IOMMU workaround widens DMA allocations because hardware can DMA past nominal bounds, which is a strong hint of silicon errata. Firmware/event handling for E-MU dock devices is asynchronous and timing-sensitive (`msleep` warm-up delays, GPIO-triggered workqueue). The chip-details table is effectively a behavior matrix; wrong entry selection misconfigures the card.
- Study notes: read `snd_emu10k1_create()` first, then jump to the relevant special init path for the card type (`ecard`, `emu_model`, `ca_cardbus_chip`, or plain Audigy/Live).

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_patch.c`
- Sample transfer/allocation backend for the EMU10K1 wavetable synth. It allocates sample RAM blocks, adds required blank head/loop padding, optionally unrolls loops to satisfy cache behavior, copies user sample data with format-dependent conversions, and frees blocks.
- Important symbols: `snd_emu10k1_sample_new()`, `snd_emu10k1_sample_free()`, constants `BLANK_LOOP_*`, `BLANK_HEAD_SIZE`.
- Dependencies: synth memory helpers (`snd_emu10k1_synth_alloc/free/memset/copy_from_user`), SoundFont sample metadata, and EMU synth memory header.
- Integration role: used by the synth operator table in `emu10k1_callback.c` to materialize SoundFont samples in card memory.
- Risks: format handling is subtle: 8-bit vs 16-bit changes shifts/fill/xor behavior, and unsupported bidirectional/reverse loops are only warned about. Loop unrolling mutates `sp->v.*` offsets in-place. User copy failure requires careful rollback.
- Study notes: the cache/loop commentary explains why the driver rewrites loop layout instead of doing a naïve copy.

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_synth.c`
- ALSA sequencer-device glue for the EMU10K1 WaveTable synth.
- Important symbols: `snd_emu10k1_synth_probe()`, `snd_emu10k1_synth_remove()`, `emu10k1_synth_driver`.
- Dependencies: `snd_emux` core, local operator setup from `snd_emu10k1_ops_setup()`, and chip memory header / voice allocator exported by the main EMU code.
- Integration role: instantiates `snd_emux`, attaches EMU-specific operators, registers the synth with ALSA sequencer, and exposes it as a `module_snd_seq_driver`.
- Risks: probe silently does nothing when `seq_ports <= 0`, so missing synth functionality can be configuration-driven rather than a hard error.
- Study notes: this file is thin; most real synth behavior lives in `emu10k1_callback.c` and `emu10k1_patch.c`.

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_synth_local.h`
- Local shared header for the EMU10K1 synth submodule.
- Important symbols: prototypes for `snd_emu10k1_sample_new/free()`, `snd_emu10k1_ops_setup()`, `snd_emu10k1_synth_get_voice()`, plus inclusion of `sound/emu10k1_synth.h`.
- Dependencies: ALSA core, EMU synth public header, kernel time header.
- Integration role: ties together the synth callback, patch-loading, and probe code without exposing extra details to the rest of the driver.
- Risks: minimal; mostly declaration-only. The typo in the comment (`defininitons`) is harmless.
- Study notes: use this as the map of synth-private entry points before diving into the implementation files.
