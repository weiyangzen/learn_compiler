## `sources/bpf-next/sound/pci/au88x0/au88x0_a3d.c`
Purpose: MMIO-side implementation of Aureal A3D source programming, cross-talk hookup, and ALSA controls for per-source 3D parameters.

Important symbols/configuration: `a3dsrc_*` helpers write HRTF, ITD, gain, atmospheric filter, delay-line, and slice control registers via `a3d_addrA/B`; `vortex_Vort3D_enable/disable/connect()` integrate A3D with XTALK and mixer routing; `snd_vortex_a3d_*` defines ALSA controls. `au88x0_a3ddata.c` is textually included for defaults like `A3dHrirImpulse` and tracking constants.

Dependencies: relies on `vortex_t`, `hwwrite/hwread`, routing/resource helpers from `au88x0_core.c`, XTALK programming from `au88x0_xtalk.*`, and ALSA control APIs from the shared driver headers.

Integration role: sits between PCM A3D playback allocation in `au88x0_core.c`/`au88x0_pcm.c` and the actual A3D hardware blocks. A3D streams route SRC output into A3D, then into XTALK, then mixer outputs.

Risks: several translation routines are unimplemented (`vortex_a3d_coord2*`, `vortex_a3d_translate_filter`), so ALSA controls do not compute meaningful spatial parameters. `snd_vortex_a3d_itd_put()` calls `vortex_a3d_coord2itd()` with `a->hrtf[...]` instead of `a->itd`, suggesting a type/logic bug. `snd_vortex_a3d_filter_info()` advertises `count = 4` but `filter_put()` reads 6 values. `snd_vortex_a3d_get()` is a stub; unregister is empty. Many getters are `#if 0`, confirming write-only, incomplete support.

Study notes: `a3dsrc_ProgramPipe()` is the clearest “known-good” path: zero time constants, unity gains, zero ITD, impulse HRTFs. `a3dsrc_ZeroStateA3D()` only zeroes slice I/O, not every source state, because `a3dsrc_ZeroState(a)` is commented out.

## `sources/bpf-next/sound/pci/au88x0/au88x0_a3d.h`
Purpose: A3D register map, array sizes, control IDs, and the in-memory `a3dsrc_t` state container.

Important symbols/configuration: `HRTF_SZ=0x38`, `DLINE_SZ=0x28`; `a3dsrc_t` holds cached HRTF, ITD, ILD, delay-line, and filter data plus `source/slice` indices and owning `vortex`. Register banks A/B and slice-global registers are defined explicitly. Address generators `a3d_addrA/B/S` encode slice/source layout.

Dependencies: used by `au88x0_a3d.c` and indirectly by core routing/PCM code.

Integration role: this header is the ABI between driver logic and the A3D hardware register layout.

Risks: `CTRLID_ILD` and `CTRLID_GAINS` both exist, but the implementation uses `CTRLID_GAINS`; naming suggests churn. Comments note uncertainty around source sizes and ITD delay-line length.

Study notes: bank A uses source stride `0x3A4`, bank B uses `0x2C8`; slice stride is `0x2000`. That difference explains why many stereo writes pack left/right halves into one 32-bit register instead of symmetric bank access.

## `sources/bpf-next/sound/pci/au88x0/au88x0_a3ddata.c`
Purpose: Static default datasets for A3D initialization and passthrough programming.

Important symbols/configuration: zero and impulse HRTFs (`A3dHrirZeros`, `A3dHrirImpulse`), test HRTFs, zero ITD delay-line, and default track constants `GainTCDefault`, `ItdTCDefault`, `HrtfTCDefault`, `CoefTCDefault`.

Dependencies: textually included into `au88x0_a3d.c`, so these are private file-scope constants rather than exported symbols.

Integration role: provides the canonical reset/passthrough coefficients used by `a3dsrc_ZeroState()` and `a3dsrc_ProgramPipe()`.

Risks: textual inclusion via `.c` is unusual and couples build structure tightly. Several arrays are marked `__maybe_unused`, suggesting partially reverse-engineered/test-only data.

Study notes: `A3dHrirImpulse` is the key identity-transfer dataset; using it for both ears is how passthrough is approximated.

## `sources/bpf-next/sound/pci/au88x0/au88x0_core.c`
Purpose: Main AU88x0 hardware core: mixer, SRC, FIFO, DMA, routing, resource management, IRQ handling, codec/SPDIF init, and top-level engine bring-up/shutdown.

Important symbols/configuration: `vortex_mixer_*`, `vortex_src_*`, `vortex_fifo_*`, `vortex_adbdma_*`, `vortex_wtdma_*`, `vortex_route*`, `vortex_adb_allocroute()`, `vortex_adb_setsrc()`, `vortex_interrupt()`, `vortex_core_init/shutdown()`. Resource classes are keyed by `VORTEX_RESOURCE_*`; routing chains are stored in ADB RAM.

Dependencies: central dependency hub for `au88x0.h` register macros, A3D/EQ/WT helpers, ALSA PCM/AC97/MIDI APIs, and low-level MMIO helpers.

Integration role: all higher-level PCM, mixer, A3D, EQ, WT, SPDIF, and codec paths eventually converge here. It allocates hardware resources, wires the dataflow graph, starts DMA, and services interrupts.

Risks: much code is reverse-engineered and comment-marked uncertain. Resource and route management depend on small linked-list-like hardware tables with “lifeboat” overflow guards; any corruption can wedge audio paths. Several paths are chip-conditional and incomplete (`WT` noted broken, AU8810 routes disabled for A3D). Some functions preserve historical oddities rather than clean abstractions. `vortex_core_init()` enables many blocks before default connections are made elsewhere.

Study notes: `vortex_adb_allocroute()` is the best entry point for understanding playback/capture topology. Playback types differ materially: ADB uses SRC+mixer, A3D uses SRC+A3D+XTALK, SPDIF bypasses mixer ownership. IRQ servicing mainly advances DMA page tables and calls `snd_pcm_period_elapsed()`.

## `sources/bpf-next/sound/pci/au88x0/au88x0_eq.c`
Purpose: Hardware EQ programming and ALSA control surface for AU8810/AU8830 equalizer and A3D bypass gain.

Important symbols/configuration: low-level `vortex_EqHw_*` MMIO writers program coefficients, gains, states, bypass gains, levels, sample rate, and control; higher-level `vortex_Eqlzr_*` manages cached state, bypass mode, and band updates; ALSA controls expose enable, per-band gain, and peaks.

Dependencies: uses `au88x0_eq.h` types, includes `au88x0_eqdata.c` for coefficient/gain tables, depends on ALSA controls and core init/shutdown paths.

Integration role: inserted into the codec playback path in `vortex_connect_codecplay()` for non-AU8820 chips; also receives A3D bypass gain programming to mix A3D output around/through EQ.

Risks: many register meanings are still inferred. `asEqCoefsPipes` has 64 elements while most coefficient writers consume 50, implying extra unused tail data. `vortex_eq_free()` does not unregister individual controls, only shuts down hardware. The bypass logic uses opaque fields (`this54`, `this28`) with comments guessing semantics.

Study notes: `vortex_Eqlzr_init()` shows full programmed sequence: zero state, set sample rate `0x11`, load “normal” coefficients, enable bypass/gains, then enable hardware. `sign_invert()` exists because the hardware saturates on `-32768`.

## `sources/bpf-next/sound/pci/au88x0/au88x0_eq.h`
Purpose: Type definitions for EQ coefficient sets, hardware state, and software-side equalizer object.

Important symbols/configuration: `auxxEqCoeffSet_t` packs left/right biquad coefficients plus gains; `eqhw_t` tracks filter count and a mode flag; `eqlzr_t` holds bypass gains, enable flags, active coefficient set, and 20 cached band gains.

Dependencies: consumed by `au88x0_eq.c`; relies on kernel integer typedefs via broader includes.

Integration role: documents the software model used to map ALSA controls onto hardware EQ programming.

Risks: field names are mostly reverse-engineering placeholders (`this08`, `this54`, etc.), so semantic intent is not self-describing.

Study notes: `this10` is the effective band count per channel; the driver initializes it to 10 and mirrors that into `eqhw.this04`.

## `sources/bpf-next/sound/pci/au88x0/au88x0_eqdata.c`
Purpose: Constant coefficient, gain, state, and level tables for EQ reset, passthrough, and “normal” 10-band operation.

Important symbols/configuration: `asEqCoefsZeros`, `asEqCoefsPipes`, `asEqCoefsNormal`, `eq_gains_normal`, `eq_gains_zero`, `eq_gains_current`, `eq_states_zero`, `asEqOutStateZeros`, `eq_levels`.

Dependencies: textually included into `au88x0_eq.c`.

Integration role: supplies canned hardware programming data for zero state, bypass pipe, and default EQ profile.

Risks: `asEqCoefsPipes` length differs from the 50-coefficient normal layout, so callers depend on only the leading subset. Data provenance is partly external (“win2k inf file”).

Study notes: `asEqCoefsNormal` is the only full, named working coefficient set in view; everything else is reset or passthrough scaffolding.

## `sources/bpf-next/sound/pci/au88x0/au88x0_game.c`
Purpose: Optional gameport support for AU88x0 cards via the Linux gameport subsystem.

Important symbols/configuration: `vortex_game_read`, `vortex_game_trigger`, `vortex_game_cooked_read`, `vortex_game_open`, `vortex_gameport_register/unregister`. Controlled by `CONFIG_GAMEPORT` reachability.

Dependencies: `linux/gameport.h`, device MMIO registers `VORTEX_GAME_LEGACY`, `VORTEX_GAME_AXIS`, `VORTEX_CTRL2`, and the driver’s `vortex_t`.

Integration role: ancillary non-audio feature, attached during card setup if configured.

Risks: cooked/raw switching depends on a fixed `msleep(20)` settle delay. The code returns `-ENOSYS` stubs when gameport support is unavailable, so callers need to tolerate absence.

Study notes: analog axes returning `AXIS_RANGE` are normalized to `-1`, which is the sentinel for “invalid/not present.”

## `sources/bpf-next/sound/pci/au88x0/au88x0_mixer.c`
Purpose: AC97 mixer/card-level mixer setup for AU88x0.

Important symbols/configuration: `snd_vortex_mixer()` creates an AC97 bus with `vortex_codec_write/read`, instantiates the codec, derives `vortex->isquad` from `ext_id`, and removes two mono master controls. `remove_ctl()` is a small helper around `snd_ctl_remove_id()`.

Dependencies: ALSA AC97 APIs plus codec MMIO accessors from core code.

Integration role: bridges the low-level AC97 transport in `au88x0_core.c` to ALSA mixer controls and channel capability detection.

Risks: `vortex->isquad` depends on a raw `ext_id & 0x80` check, so quad detection is codec-specific. Control removal is name-based and assumes AC97 default control naming.

Study notes: this file is narrow in scope; most actual mixer signal routing lives in `au88x0_core.c`, not here.

## `sources/bpf-next/sound/pci/au88x0/au88x0_mpu401.c`
Purpose: MIDI UART initialization for the AU88x0’s integrated MPU-401-compatible interface.

Important symbols/configuration: `snd_vortex_midi()` toggles legacy vs integrated MMIO mode depending on `MPU401_HW_AUREAL`, resets the UART, checks for `MPU401_ACK`, enables `IRQ_MIDI`, and creates an ALSA rawmidi device.

Dependencies: ALSA `snd_mpu401_uart_new`, core MMIO registers `VORTEX_CTRL`, `VORTEX_CTRL2`, `VORTEX_MIDI_CMD/DATA`, and interrupt handling in `vortex_interrupt()`.

Integration role: optional MIDI endpoint layered onto the card once the core is initialized.

Risks: legacy fallback hardcodes port `0x330`. Failure paths partly undo hardware enablement, but setup is still fairly stateful. The mode field composition in `CTRL2` is opaque.

Study notes: integrated MMIO mode is preferred when supported; otherwise the driver exposes a legacy-port MPU401 device as a compatibility fallback.

## `sources/bpf-next/sound/pci/au88x0/au88x0_pcm.c`
Purpose: ALSA PCM frontend for AU88x0 ADB/SPDIF/A3D/WT/I2S streams, including runtime constraints, DMA setup, trigger control, position reporting, SPDIF controls, and per-subdevice PCM volume controls.

Important symbols/configuration: per-device `snd_pcm_hardware` structs, `VORTEX_PCM_TYPE()` hack storing type in `pcm->name[40]`, standard ALSA callbacks `snd_vortex_pcm_*`, SPDIF kcontrols, and `snd_vortex_new_pcm()`.

Dependencies: heavy dependence on `au88x0_core.c` for route allocation, DMA setup, format conversion, SRC programming, FIFO control, and mixer volume application.

Integration role: user-facing PCM layer. It allocates hardware routes in `hw_params`, configures DMA in `prepare`, starts/stops FIFOs in `trigger`, and maps user controls to mixer gain state.

Risks: `VORTEX_PCM_TYPE()` abusing a character in `pcm->name` is brittle. WT support is explicitly described as non-working. Playback and capture share the same ops struct, relying on lower layers and runtime state rather than distinct handlers. SPDIF rate control only reprograms hardware; stream conflicts are handled elsewhere.

Study notes: the most important control flow is `hw_params -> vortex_adb_allocroute() -> prepare -> vortex_adbdma_setmode()/vortex_adb_setsrc() -> trigger`. PCM playback volume works by remembering which mixin resources were allocated per subdevice.

## `sources/bpf-next/sound/pci/au88x0/au88x0_synth.c`
Purpose: Early wavetable (WT) synthesis support and WT-to-mixer routing helpers.

Important symbols/configuration: `vortex_wt_setstereo`, `vortex_wt_setdsout`, `vortex_wt_allocroute`, `vortex_wt_connect`, `vortex_wt_SetReg`, `vortex_wt_init`. Several core helpers are forward-declared because they live in `au88x0_core.c`.

Dependencies: `au88x0_wt.h` register macros, FIFO/routing/mixer helpers from core, and `vortex_t` state.

Integration role: configures WT banks/voices and connects their outputs into normal playback mixers. PCM WT device support in `au88x0_pcm.c` depends on this.

Risks: file comment says WT DMA “does not run yet”; that matches the experimental feel. Register semantics are only partly known, and many commented-out helpers show missing high-level synthesis functions. The forward declarations indicate tight coupling to other translation units.

Study notes: `vortex_wt_SetReg()` is the central register abstraction; bank-level regs are accepted only for selected register IDs, voice-level regs otherwise. `vortex_wt_connect()` maps six WT routes per block into playback mixers.

## `sources/bpf-next/sound/pci/au88x0/au88x0_wt.h`
Purpose: WT register-address macros and voice state structure.

Important symbols/configuration: bank/voice address macros (`WT_CTRL`, `WT_SRAMP`, `WT_STEREO`, `WT_PARM`, `WT_DELAY`, etc.), `NR_WT_PB=0x20`, and `wt_voice_t` cached parameter fields.

Dependencies: consumed by `au88x0_synth.c` and likely other WT code in the wider driver.

Integration role: defines the MMIO layout contract for wavetable banks and voices.

Risks: comments acknowledge incomplete understanding of parameter registers. Many addresses are computed by layering bit shifts, so off-by-one misunderstandings would be hard to debug.

Study notes: banks are 32 voices each, with a `0x8000` register boundary; that explains why some APIs accept either voice or bank indices depending on register class.

## `sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.c`
Purpose: Programs the XTALK cross-talk cancellation hardware and stores all known coefficient/delay/gain presets.

Important symbols/configuration: large constant tables for “wide,” “narrow,” “diamond,” pipe, and zero modes; low-level `vortex_XtalkHw_Set*` writers for EQ/XT coefficients, states, gains, delay, delay lines, sample rate, and control; higher-level `ProgramPipe/ProgramXtalkWide/ProgramXtalkNarrow/ProgramDiamondXtalk`.

Dependencies: `au88x0_xtalk.h`, MMIO helpers, and `vortex_t`.

Integration role: sits after A3D slices in the A3D playback path. `Vort3DRend_Initialize()` in `au88x0_a3d.c` selects one XTALK preset and enables the block.

Risks: almost entirely reverse-engineered constants. Right-channel XT programming frequently reuses left-channel constants. Many getters are disabled. Mode correctness depends on opaque presets rather than computed transforms.

Study notes: `vortex_XtalkHw_ZeroState()` is a good map of the whole hardware state vector. XTALK control appears centered on register `0x24660`, which packs enable, sample rate, and delay fields.

## `sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.h`
Purpose: XTALK public type/mode definitions and prototypes.

Important symbols/configuration: sizes `XTDLINE_SZ`, `XTGAINS_SZ`, `XTINST_SZ`; mode constants `XT_HEADPHONE`, `XT_SPEAKER0`, `XT_SPEAKER1`, `XT_DIAMOND`; array typedefs for gains, states, coefficients, and delay lines.

Dependencies: included by A3D code and XTALK implementation.

Integration role: the narrow API surface through which A3D setup drives XTALK.

Risks: duplicated prototype for `vortex_XtalkHw_ProgramPipe()`. Header comment/file name still says `cxtalk`, reflecting historical naming drift.

Study notes: only a minimal subset of XTALK functions is exposed; most programming detail stays private to the `.c` file.

## `sources/bpf-next/sound/pci/aw2/Makefile`
Purpose: Kernel build glue for the Audiowerk2 driver.

Important symbols/configuration: `snd-aw2-y := aw2-alsa.o aw2-saa7146.o`; `obj-$(CONFIG_SND_AW2) += snd-aw2.o`.

Dependencies: kbuild only.

Integration role: declares a two-object composite module controlled by `CONFIG_SND_AW2`.

Risks: none in isolation.

Study notes: `aw2-tsl.c` is not built separately because it is textually included from `aw2-saa7146.c`.

## `sources/bpf-next/sound/pci/aw2/aw2-alsa.c`
Purpose: ALSA-facing Audiowerk2 PCI driver: probe, card setup, PCM devices, capture-route control, and interaction with the SAA7146 backend.

Important symbols/configuration: `struct aw2`, `struct aw2_pcm_device`, `snd_aw2_create()`, `snd_aw2_probe()`, playback/capture PCM callbacks, `snd_aw2_new_pcm()`, and `aw2_control` for analog/digital capture route.

Dependencies: PCI core, ALSA core/PCM/control APIs, and the backend in `aw2-saa7146.*`.

Integration role: top-level module entry point. It allocates the ALSA card, maps BAR0, initializes the backend, creates three PCM devices, and exposes one capture-route selector.

Risks: fixed 44.1 kHz-only hardware descriptions. `devm_request_irq()` is called with `pci->irq` before `chip->irq` is updated, but that matches the real IRQ source; the later assignment is only bookkeeping. Playback/capture callbacks do not implement `hw_params` because the backend directly uses ALSA-managed contiguous buffers and runtime DMA fields at prepare time.

Study notes: there are separate PCM devices for analog playback, digital playback, and capture rather than one multiplexed device. Synchronization uses `mutex` for prepare paths and `spinlock` for trigger paths.

## `sources/bpf-next/sound/pci/aw2/aw2-saa7146.c`
Purpose: Low-level SAA7146 transport layer for Audiowerk2: chip init/reset, DMA programming, IRQ dispatch, hardware pointer reporting, and input-route toggling.

Important symbols/configuration: `WRITEREG/READREG`, static callback arrays `arr_substream_it_*`, `snd_aw2_saa7146_setup/free`, `*_pcm_init_*`, `*_pcm_trigger_*`, `snd_aw2_saa7146_interrupt`, `snd_aw2_saa7146_get_hw_ptr_*`, and `snd_aw2_saa7146_use_digital_input()`.

Dependencies: `saa7146.h` register definitions, `aw2-saa7146.h` public API, and `aw2-tsl.c` for timeslot layout tables.

Integration role: backend hardware abstraction used exclusively by `aw2-alsa.c`. ALSA callbacks hand it DMA base/size and start/stop commands; IRQ handler calls stored PCM period callbacks.

Risks: callback arrays are file-static globals, so they are not per-device; multiple cards would share them. Pointer computation subtracts runtime buffer virtual pointers from hardware PCI address registers, relying on ALSA continuous DMA mapping assumptions. The digital/analog input switch is documented as flaky and noisy. `aw2-tsl.c` inclusion is another tight build-time coupling.

Study notes: `snd_aw2_saa7146_get_limit()` computes the SAA7146 DMA interrupt granularity from ALSA period size. Trigger start/stop mainly manipulate `MC1` transfer-enable bits and audio port WS routing.

## `sources/bpf-next/sound/pci/aw2/aw2-saa7146.h`
Purpose: Public backend API and minimal state for the Audiowerk2 SAA7146 layer.

Important symbols/configuration: playback/capture stream counts and IDs, callback typedef `snd_aw2_saa7146_it_cb`, callback parameter struct, backend state `struct snd_aw2_saa7146 { void __iomem *base_addr; }`, and function prototypes for setup, DMA init, triggers, IRQ, pointer queries, and digital-input routing.

Dependencies: shared by `aw2-alsa.c` and `aw2-saa7146.c`.

Integration role: formal interface between ALSA/card logic and the SAA7146 hardware layer.

Risks: the public state struct is intentionally tiny; backend behavior depends on file-static globals not reflected here, which makes the API less self-contained.

Study notes: stream numbering is fixed: analog playback `0`, digital playback `1`, analog capture `0`.

## `sources/bpf-next/sound/pci/aw2/aw2-tsl.c`
Purpose: Constant timeslot-list programming for the SAA7146 audio serial interface used by Audiowerk2.

Important symbols/configuration: bitfield macros `TSL_*` and two eight-entry tables `tsl1[]` and `tsl2[]` describing word-select/data-slot mapping for analog/digital input/output lanes.

Dependencies: textually included by `aw2-saa7146.c`.

Integration role: `snd_aw2_saa7146_setup()` writes these tables into `TSL1`/`TSL2` hardware registers to establish the card’s serial audio routing.

Risks: inclusion-as-source again prevents independent compilation/testing. The mapping is hardware-specific and sparsely abstracted.

Study notes: comments are valuable here; they explain the exact WS/SD pin usage and timing layout much better than the code alone.

## `sources/bpf-next/sound/pci/aw2/saa7146.h`
Purpose: Register and bitfield definitions for the Philips SAA7146 bridge as used by Audiowerk2.

Important symbols/configuration: offsets for DMA base/protection/page regs, interrupt/status regs, audio config regs, TSL areas, and many bitfield macros (`A1_out`, `TR_E_A1_OUT`, `WS*_CTRL`, `A2_CLKSRC`, etc.).

Dependencies: consumed by `aw2-saa7146.c` and indirectly by the ALSA frontend.

Integration role: the hardware register vocabulary for the entire AW2 backend.

Risks: raw bit-shift macros are terse and require careful usage; some names encode position rather than full masks/values, so callers multiply or combine them manually.

Study notes: `PCI_BT_A`, `ACON1`, `ACON2`, `MC1`, and the `Page*/Base*/Prot*` DMA registers are the key areas to understand before tracing AW2 playback/capture behavior.
