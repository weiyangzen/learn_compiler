## `sources/bpf-next/sound/drivers/mtpav.c`
Purpose: ALSA rawmidi driver for the MOTU MidiTimePiece AV over a PC parallel port, including input IRQ handling, output timer-driven draining, and port naming/mapping for local, remote, computer, ADAT, and broadcast endpoints.

Key symbols/config: module params `index`, `id`, `port`, `irq`, `hwports`; core state in `struct mtpav`/`struct mtpav_port`; low-level port access via `snd_mtpav_getreg`, `snd_mtpav_send_byte`, `snd_mtpav_read_bytes`; ALSA hooks in `snd_mtpav_{input,output}_{open,close,trigger}`; platform bootstrap in `alsa_card_mtpav_init`.

Dependencies: Linux platform/IO/IRQ/timer APIs, direct `inb/outb` parallel-port register access, ALSA rawmidi/card APIs.

Integration role: builds one platform driver/device pair, allocates rawmidi substreams, maps subdevice numbers to MTP hardware port selectors, enables parallel-port IRQs for input and a software timer for output pacing.

Risks/study notes: several visible edge cases deserve scrutiny: `translate_subdevice_to_hwport()` ADAT check uses `chip->num_ports + MTPAV_PIDX_ADAT` while naming/counting logic uses `chip->num_ports * 2 + ...`; `snd_mtpav_set_name()` hard-codes `>= 8` for remote ports instead of `>= chip->num_ports`; `snd_mtpav_output_trigger()` tests `MTPAV_MODE_OUTPUT_TRIGGERED` before setting it, which looks inverted and could break timer refcounting.

## `sources/bpf-next/sound/drivers/mts64.c`
Purpose: ALSA rawmidi + control driver for the ESI Miditerminal 4140, using the parport subsystem for MIDI I/O and SMPTE control.

Key symbols/config: card/module arrays `index[]`, `id[]`, `enable[]`; device state in `struct mts64`; parport protocol helpers `mts64_{read,write_command,write_data,write_midi}`; SMPTE controls via ALSA kcontrols (`mts64_ctl_smpte_*`); attach/probe flow split between `parport_driver` and `platform_driver`.

Dependencies: parport core (`struct parport`, `struct pardevice`), ALSA rawmidi/control/card APIs, IRQ callback via parport callbacks rather than explicit `request_irq`.

Integration role: parport discovery creates platform devices; platform probe claims the port, verifies device presence, creates rawmidi substreams and SMPTE controls, and registers the ALSA card.

Risks/study notes: `mts64_write_midi()` changes output port but never updates `current_midi_output_port`, so the port-select command may be redundantly resent for every byte; `snd_mts64_rawmidi_output_trigger()` ignores `up` and always drains output; `mts64_device_ready()` comments say BUSY clear means ready, but the code returns success when the masked BUSY bit is nonzero, so either the comment or the logic is misleading and worth checking against hardware docs.

## `sources/bpf-next/sound/drivers/opl3/Makefile`
Purpose: build rules for the OPL3 FM support library and sequencer synth pieces.

Key symbols/config: `snd-opl3-lib-y := opl3_lib.o opl3_synth.o`; `snd-opl3-synth-y := opl3_seq.o opl3_midi.o opl3_drums.o`; optional `opl3_oss.o` gated by `CONFIG_SND_SEQUENCER_OSS`; objects exported under `CONFIG_SND_OPL3_LIB`, `CONFIG_SND_OPL4_LIB`, and `CONFIG_SND_OPL3_LIB_SEQ`.

Dependencies: Kbuild config symbols decide whether the low-level library is shared by both OPL3 and OPL4 users and whether sequencer/OSS glue is built.

Integration role: defines the split between reusable FM-chip control code and sequencer-facing synth code.

Risks/study notes: `snd-opl3-lib.o` is shared by both OPL3 and OPL4 configs, so changes in low-level FM helpers affect both driver families.

## `sources/bpf-next/sound/drivers/opl3/opl3_drums.c`
Purpose: implements internal OPL2/OPL3 percussion mode, mapping MIDI drum notes to the chip’s fixed percussion voices.

Key symbols/config: `snd_opl3_drum_table[47]` maps MIDI notes 35..81 to percussion bits; static `snd_opl3_drum_voice` and `snd_opl3_drum_note` presets define operators/register values for bass drum, hi-hat, snare, tom, cymbal; exported entry points are `snd_opl3_load_drums()` and `snd_opl3_drum_switch()`.

Dependencies: `struct snd_opl3`, register constants and `snd_opl3_regmap` from `opl3_voice.h`, `snd_opl3_calc_volume()` from `opl3_midi.c`.

Integration role: loaded by the sequencer path when `use_internal_drums` is enabled; programs fixed percussion voices and toggles the `OPL3_REG_PERCUSSION` register during note on/off.

Risks/study notes: entirely table-driven and hard-coded to the chip’s percussion layout; only notes 35..81 are handled; pan logic is coarse threshold-based and tied to GM pan values.

## `sources/bpf-next/sound/drivers/opl3/opl3_lib.c`
Purpose: low-level OPL2/OPL3/OPL4 FM chip support: register writes, hardware detection, timer objects, interrupt dispatch, object creation, hwdep creation, and core initialization.

Key symbols/config: `snd_opl2_command()` vs `snd_opl3_command()` implement timing-sensitive register writes; `snd_opl3_detect()` probes chip/timer behavior and resolves hardware type; timer helpers create ALSA `snd_timer` devices; `snd_opl3_create()`, `snd_opl3_init()`, `snd_opl3_hwdep_new()` are the main exported constructors.

Dependencies: direct port I/O, ALSA card/device/timer/hwdep/seq-device APIs, `opl3_voice.h` for synth-facing helpers.

Integration role: foundational library used by OPL3 devices directly and by OPL4, which embeds an OPL3 FM block; also provides the interrupt entry point `snd_opl3_interrupt()` for callers that wire chip IRQs.

Risks/study notes: detection mutates timer/test registers as part of probing; hardware classes `OPL3_HW_OPL3_SV`, `..._CS`, `..._FM801` bypass detection and timers; resource ownership is split between `snd_device_new()` lifecycle and optional I/O-port reservation.

## `sources/bpf-next/sound/drivers/opl3/opl3_midi.c`
Purpose: MIDI-event engine for OPL synth playback, covering volume/pitch conversion, voice allocation, note lifecycle, controller handling, and timer-based fixed-duration note-off.

Key symbols/config: `opl3_volume_table` and `opl3_note_table`; `snd_opl3_calc_volume()` and `snd_opl3_calc_pitch()` translate MIDI semantics to FM register fields; `opl3_get_voice()` chooses 2-op/4-op voices; `snd_opl3_note_on/off()`, `snd_opl3_control()`, `snd_opl3_timer_func()` drive runtime behavior.

Dependencies: patch lookup/loading from `opl3_synth.c`, drum support from `opl3_drums.c`, channel/controller state from ALSA sequencer MIDI helpers, shared state in `struct snd_opl3`.

Integration role: bound into `opl3_ops` by `opl3_seq.c` and also used indirectly by OSS-sequencer emulation.

Risks/study notes: allocation policy is heuristic and time-based, not fairness-based; `use_internal_drums` globally diverts note-on/off on drum channels; extra-program chaining via `fm->modes` is limited to one extra allocation to avoid loops; state is highly mutable under `voice_lock`, so voice bookkeeping bugs would be audible.

## `sources/bpf-next/sound/drivers/opl3/opl3_oss.c`
Purpose: OSS sequencer emulation layer on top of the OPL3 sequencer/MIDI engine.

Key symbols/config: `oss_callback` for open/close/ioctl/load_patch/reset; `snd_opl3_oss_create_port()` allocates an ALSA sequencer port and MIDI channel set for OSS semantics; `snd_opl3_load_patch_seq_oss()` imports `struct sbi_instrument` patches into bank 127.

Dependencies: built only with `CONFIG_SND_SEQUENCER_OSS`; relies on sequencer APIs, `opl3_ops`, and patch-loading helpers from `opl3_synth.c`.

Integration role: optional companion to the normal ALSA sequencer port, providing OSS-compatible synth registration and patch upload/ioctl behavior.

Risks/study notes: `snd_opl3_init_seq_oss()` calls `snd_device_register()` only when `snd_opl3_oss_create_port(opl3)` returns nonzero, which looks inverted; OSS ioctl coverage is intentionally narrow and rejects obsolete operations rather than emulating them.

## `sources/bpf-next/sound/drivers/opl3/opl3_seq.c`
Purpose: ALSA sequencer-facing wrapper for the OPL3 FM synth.

Key symbols/config: module param `use_internal_drums`; lifecycle helpers `snd_opl3_synth_{use_inc,use_dec,setup,cleanup}`; port subscription callbacks `snd_opl3_synth_use/unuse`; exported MIDI op table `opl3_ops`; sequencer device probe/remove in `opl3_seq_driver`.

Dependencies: ALSA sequencer kernel-client APIs, hwdep mutual exclusion (`hwdep->open_mutex`), OPL3 MIDI/drum logic from sibling files.

Integration role: creates a kernel sequencer client/port, resets synth state on subscription, optionally enables internal percussion mode, and routes sequencer events into `snd_midi_process_event()`.

Risks/study notes: `use_internal_drums` is global module state, not per-card; setup/cleanup rely on `hwdep->used` and open mutex rather than separate synth-specific refcounts; this file is the bridge that switches `opl3->synth_mode` between SEQ and SYNTH behaviors.

## `sources/bpf-next/sound/drivers/opl3/opl3_synth.c`
Purpose: hwdep/ioctl/write interface plus FM patch storage/lookup/reset logic for OPL chips.

Key symbols/config: `snd_opl3_ioctl()` supports direct FM ioctls (`INFO`, `RESET`, `PLAY_NOTE`, `SET_VOICE`, `SET_PARAMS`, `SET_MODE`, `SET_CONNECTION`, optionally `CLEAR_PATCHES`); patch management lives in `snd_opl3_load_patch()`, `snd_opl3_find_patch()`, `snd_opl3_clear_patches()`; register programming helpers are `snd_opl3_play_note()`, `snd_opl3_set_voice()`, `snd_opl3_set_params()`.

Dependencies: `sound/asound_fm.h` ABI structs, `opl3_voice.h`, optional sequencer support for patch loading.

Integration role: exposes a direct user/kernel control surface for FM programming and stores the patch library later consumed by `opl3_midi.c`.

Risks/study notes: patch hash key `(prog + bank) % OPL3_PATCH_HASH_SIZE` is intentionally simple and collision-heavy; no locking around patch-table mutation is visible here; direct register ioctls trust user-provided voice/parameter ranges except for local bounds checks.

## `sources/bpf-next/sound/drivers/opl3/opl3_voice.h`
Purpose: shared internal header for the OPL3 driver family.

Key symbols/config: function prototypes for sequencer lifecycle, MIDI callbacks, drum helpers, and optional OSS hooks; extern declarations for `snd_opl3_regmap`, `use_internal_drums`, and `opl3_ops`.

Dependencies: includes `sound/opl3.h` and gates OSS declarations with `CONFIG_SND_SEQUENCER_OSS`.

Integration role: centralizes cross-file contracts among `opl3_{seq,midi,drums,oss,synth,lib}.c`.

Risks/study notes: this header is the internal API surface; mismatches here would break multiple translation units, especially the optional OSS/no-OSS split.

## `sources/bpf-next/sound/drivers/opl4/Makefile`
Purpose: build rules for OPL4 FM/wavetable support.

Key symbols/config: `snd-opl4-lib-y := opl4_lib.o opl4_mixer.o`, optional `opl4_proc.o` under `CONFIG_SND_PROC_FS`, synth objects `opl4_seq.o opl4_synth.o yrw801.o`; built under `CONFIG_SND_OPL4_LIB` and `CONFIG_SND_OPL4_LIB_SEQ`.

Dependencies: Kbuild config decides whether proc-memory access and sequencer synth pieces are included.

Integration role: separates the base codec/mixer/proc support from the sequencer wavetable synth.

Risks/study notes: `yrw801.o` is part of the synth object set, so the static ROM-region database is compiled only when sequencer support is enabled.

## `sources/bpf-next/sound/drivers/opl4/opl4_lib.c`
Purpose: low-level OPL4 access library: register I/O, external memory read/write, chip detection, resource setup, mixer/proc creation, sequencer-device creation, and combined OPL4+embedded OPL3 instantiation.

Key symbols/config: `snd_opl4_{write,read,read_memory,write_memory}`; `snd_opl4_enable_opl4()` and `snd_opl4_detect()`; constructor `snd_opl4_create()`; optional sequencer-device helper `snd_opl4_create_seq_dev()`.

Dependencies: `opl4_local.h`, direct FM/PCM port I/O, ALSA device/seq-device APIs, and `snd_opl3_create()` for the FM half.

Integration role: owns OPL4 hardware detection/resources, then creates the companion OPL3 object on the FM ports and re-enables OPL4 mode afterward.

Risks/study notes: memory block transfers happen while holding `reg_lock`; OPL4 detection depends on specific register readback semantics; the OPL4 constructor is also responsible for setting up mixer/proc and optional sequencer device, so failure paths cross several subsystems.

## `sources/bpf-next/sound/drivers/opl4/opl4_local.h`
Purpose: internal register map, struct definitions, and cross-file declarations for the OPL4 driver.

Key symbols/config: register addresses/bit masks for tone, pitch, level, misc, LFO, envelopes, mixer, and status; `OPL4_MAX_VOICES`; core runtime structs `opl4_sound`, `opl4_region`, `opl4_voice`, `snd_opl4`; declarations for mixer/proc/seq/synth/YRW801 helpers.

Dependencies: includes public `sound/opl4.h`; conditionally exposes proc and sequencer pieces.

Integration role: this is the ABI-like hardware description layer used by all OPL4 implementation files.

Risks/study notes: constants must match the hardware manual exactly; the header encodes both register semantics and the static wavetable-synth model, so incorrect field use would silently skew synthesis.

## `sources/bpf-next/sound/drivers/opl4/opl4_mixer.c`
Purpose: exposes two ALSA mixer controls for OPL4 FM and wavetable playback attenuation.

Key symbols/config: shared `snd_opl4_ctl_{info,get,put}` operate on chip registers named in `private_value`; controls are `FM Playback Volume` and `Wavetable Playback Volume`; `snd_opl4_create_mixer()` appends `,OPL4` to `card->mixername`.

Dependencies: ALSA control API plus OPL4 register read/write helpers.

Integration role: lightweight mixer frontend for the OPL4’s on-chip FM/PCM mix registers.

Risks/study notes: control values are inverted (`7 - regbits`) to present a user-facing increasing volume scale; mixer-name concatenation assumes an initialized and sufficiently sized destination string.

## `sources/bpf-next/sound/drivers/opl4/opl4_proc.c`
Purpose: procfs-style memory window exposing OPL4 ROM/SRAM contents for read/write access.

Key symbols/config: `snd_opl4_mem_proc_{open,release,read,write}`; serialized by `opl4->access_mutex` and `memory_access`; entry name `opl4-mem`; size depends on hardware variant.

Dependencies: ALSA info-entry API, `vmalloc`, user copy helpers, OPL4 memory read/write functions.

Integration role: optional diagnostics/tooling surface for direct sample-ROM/SRAM inspection or modification.

Risks/study notes: read/write allocate `count` bytes with `vmalloc` per call, so very large user requests can be expensive; open/release serializes access but not per-read size; write capability is enabled only for non-ML OPL4 variants.

## `sources/bpf-next/sound/drivers/opl4/opl4_seq.c`
Purpose: ALSA sequencer wrapper for the OPL4 wavetable synth.

Key symbols/config: module param `volume_boost`; subscription callbacks `snd_opl4_seq_use/unuse`; local MIDI-op table `opl4_ops`; `snd_opl4_seq_probe()` verifies YRW801 ROM, creates a MIDI channel set and a sequencer client/port.

Dependencies: ALSA sequencer APIs, `snd_yrw801_detect()`, synth callbacks from `opl4_synth.c`.

Integration role: creates the OPL4 wavetable sequencer client only on supported ROM-equipped hardware and routes MIDI events into the wavetable synth engine.

Risks/study notes: in `snd_opl4_seq_use()`, `opl4->used++` happens before `snd_opl4_seq_use_inc()`, and an early error return would leave `used` incremented; sequencer support is unavailable on `OPL3_HW_OPL4_ML` per the library-side gating.

## `sources/bpf-next/sound/drivers/opl4/opl4_synth.c`
Purpose: wavetable MIDI synthesis engine for OPL4, including pitch/volume math, voice allocation, note on/off, per-channel controller updates, and GM/GS-oriented behavior.

Key symbols/config: large pitch and attenuation tables (`snd_opl4_pitch_map`, `snd_opl4_volume_table`); voice/iterator helpers `snd_opl4_do_for_{note,channel,all}`; register update helpers for volume, pan, vibrato, pitch, tone params; voice allocator `snd_opl4_get_voice()`; public entry points `snd_opl4_note_on/off`, `snd_opl4_control`, `snd_opl4_sysex`, `snd_opl4_synth_reset/shutdown`.

Dependencies: `opl4_local.h`, ALSA MIDI-channel state, and static instrument definitions from `yrw801.c`.

Integration role: consumes sequencer MIDI events and translates them into OPL4 voice/register programming against the YRW801-based sound set.

Risks/study notes: voice stealing is simple oldest-off-then-oldest-on; many controllers are ignored or only partially supported; note-on is two-phase because tone-header loading must complete before some registers are programmed.

## `sources/bpf-next/sound/drivers/opl4/yrw801.c`
Purpose: detects the Yamaha YRW801 ROM and embeds the static General MIDI/drum region database used by the OPL4 wavetable synth.

Key symbols/config: `snd_yrw801_detect()` checks ROM signature/version through OPL4 memory reads; hundreds of `regions_*` arrays encode key splits and `opl4_sound` parameters; exported `snd_yrw801_regions[0x81]` indexes 128 GM programs plus one drum set.

Dependencies: `opl4_local.h`, OPL4 memory-read helper.

Integration role: pure data/config backend for `opl4_synth.c`; note selection chooses 1-2 layered regions from this table.

Risks/study notes: driver behavior is tightly coupled to YRW801 contents and layout; there is no dynamic sample/instrument loading path in the shown code, so this static table is effectively the synth’s sound bank ABI.

## `sources/bpf-next/sound/drivers/pcmtest.c`
Purpose: virtual ALSA PCM driver for testing and fuzzing playback/capture paths, with timer-driven pointer simulation, synthetic capture data, playback-pattern verification, injected delays/errors, and debugfs observability.

Key symbols/config: module params for enablement, fill mode, delays, and callback error injection; runtime iterator `struct pcmtst_buf_iter`; timer callback `timer_timeout()`; fill/check helpers for interleaved and non-interleaved access; debugfs endpoints `pc_test`, `ioctl_test`, and per-channel `fill_pattern*`.

Dependencies: ALSA PCM/card APIs, managed DMA buffers, timers, debugfs, random bytes, platform-device bootstrap.

Integration role: registers a synthetic PCM device with up to 8 playback and 8 capture substreams; simulates hardware pointer movement entirely in software and exposes test results through global debugfs files.

Risks/study notes: pattern buffers and test-result flags are global, not per-substream/card; fixed 5 Hz timer cadence can distort high-rate/small-period behavior, which the file comments already acknowledge; `pattern_read()` reads up to `MAX_PATTERN_LEN` rather than current pattern length, so consumers must consult the companion `_len` files.

## `sources/bpf-next/sound/drivers/pcsp/Makefile`
Purpose: build rules for the PC speaker ALSA driver.

Key symbols/config: `snd-pcsp-y := pcsp.o pcsp_lib.o pcsp_mixer.o pcsp_input.o`; object enabled by `CONFIG_SND_PCSP`.

Dependencies: single-module composition combining top-level probe, PCM engine, mixer, and input-beep support.

Integration role: keeps all PC speaker functionality in one module.

Risks/study notes: shared global state in the implementation means this object set is effectively singleton-oriented.

## `sources/bpf-next/sound/drivers/pcsp/pcsp.c`
Purpose: top-level platform-driver/card setup for the PC speaker ALSA driver.

Key symbols/config: module params `index`, `id`, `enable`, `nopcm`; global singleton `struct snd_pcsp pcsp_chip`; `snd_pcsp_create()` derives timer/divider capability from `hrtimer_resolution` and `loops_per_jiffy`; probe path wires input-beeper support and optionally PCM/mixer registration.

Dependencies: platform driver model, ALSA card APIs, hrtimer setup, PC speaker input helper, PCM/mixer helpers from sibling files.

Integration role: owns driver initialization/shutdown/suspend, card metadata, and the policy that falls back to beep-only (`nopcm`) mode on poor timer resolution.

Risks/study notes: singleton design rejects any `devnum != 0`; PCM capability depends on timing quality and can be disabled at runtime; cleanup only stops ongoing sound and relies on managed card/device lifetimes elsewhere.

## `sources/bpf-next/sound/drivers/pcsp/pcsp.h`
Purpose: internal constants, timing formulas, and shared state for the PC speaker driver.

Key symbols/config: PIT/divider/rate/period macros (`CALC_DIV`, `PCSP_PERIOD_NS`, etc.); `struct snd_pcsp` holds card/pcm/input/timer/runtime state; externs for timer callback, sync stop, PCM, and mixer constructors.

Dependencies: hrtimer, PIT/i8253 constants, ALSA forward declarations.

Integration role: common contract between probe/input/PCM/mixer pieces.

Risks/study notes: timing math is tightly tied to PIT behavior and the selected “treble” divider; the single exported `pcsp_chip` reinforces the global singleton model.

## `sources/bpf-next/sound/drivers/pcsp/pcsp_input.c`
Purpose: integrates the legacy PC speaker as an input “beeper” device, handling `EV_SND` bell/tone requests.

Key symbols/config: low-level `pcspkr_do_sound()` programs PIT channel 2 and port `0x61`; `pcspkr_input_event()` maps `SND_BELL`/`SND_TONE` to PIT counts; `pcspkr_input_init()` allocates/registers the input device.

Dependencies: input subsystem, raw port I/O, global `pcsp_chip`, `i8253_lock`.

Integration role: lets non-PCM clients use the same hardware for simple beeps when PCM playback is inactive.

Risks/study notes: events are ignored while PCM timer playback is active or `pcsp_chip.pcspkr` is false; only `EV_SND` bell/tone are supported.

## `sources/bpf-next/sound/drivers/pcsp/pcsp_input.h`
Purpose: tiny internal header for PC speaker input helpers.

Key symbols/config: declarations for `pcspkr_input_init()` and `pcspkr_stop_sound()`.

Dependencies: consumed by `pcsp.c` and `pcsp_input.c`.

Integration role: keeps the beeper/input interface separate from the PCM engine.

Risks/study notes: minimal surface; changes here ripple only to the PC speaker top-level code.

## `sources/bpf-next/sound/drivers/pcsp/pcsp_lib.c`
Purpose: PCM playback engine for the PC speaker, using hrtimer callbacks and PIT programming to approximate sampled audio.

Key symbols/config: module param `nforce_wa`; timer path `pcsp_timer_update()`, `pcsp_pointer_update()`, `pcsp_do_timer()`; playback lifecycle `snd_pcsp_playback_{open,prepare,trigger,pointer,close}`; workqueue callback `pcsp_call_pcm_elapsed()` defers `snd_pcm_period_elapsed()` out of timing-sensitive context.

Dependencies: ALSA PCM APIs, hrtimers, PIT/i8253 port programming, workqueues, global `pcsp_chip`.

Integration role: provides the optional PCM half of the PC speaker driver, exposing a mono playback-only device with managed DMA buffer and fixed-rate characteristics.

Risks/study notes: mono-only and timing-sensitive by design; global singleton/workqueue state means concurrent instances are not a goal; sample output quality depends on hrtimer precision and platform quirks, with an explicit `nforce_wa` degraded-sound workaround.
