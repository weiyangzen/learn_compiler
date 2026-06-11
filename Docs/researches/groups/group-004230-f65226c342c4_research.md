## `sources/bpf-next/sound/isa/msnd/msnd.c`
- Purpose: shared ALSA core for Turtle Beach MultiSound cards. It handles DSP command transport, IRQ enable/disable, queue management in shared SRAM, and ALSA PCM playback/capture ops.
- Important symbols: `snd_msnd_init_queue()`, `snd_msnd_send_dsp_cmd()`, `snd_msnd_send_word()`, `snd_msnd_upload_host()`, `snd_msnd_enable_irq()/disable_irq()/force_irq()`, `snd_msnd_DAPQ()`/`snd_msnd_DARQ()`, `snd_msnd_pcm()`.
- PCM integration: `snd_msnd_playback_*` and `snd_msnd_capture_*` expose fixed MMIO-backed DMA areas from `mappedbase`; `prepare()` rewrites DSP queue descriptors, `trigger()` sends `HDEX_*` commands, `pointer()` reports `playDMAPos`/`captureDMAPos` updated by interrupts in `msnd_pinnacle.c`.
- Dependencies: Linux port I/O (`inb/outb`), MMIO queue descriptors (`readw/writew`), ALSA PCM core, and register/layout constants from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: IRQ refcount can go negative in `snd_msnd_disable_irq()` and still proceeds; `snd_msnd_dsp_write_flush()` sleeps based on estimated period timing rather than explicit DSP completion; `snd_msnd_DAPQ()` uses a `static int play_banks_submitted`, which is shared across devices/cards, not per-device.
- Study notes: playback and capture use 2-3 SRAM banks with descriptors in `DAPQ_DATA_BUFF`/`DARQ_DATA_BUFF`; the exported helpers are the API boundary consumed by probe/reset/mixer logic elsewhere.

## `sources/bpf-next/sound/isa/msnd/msnd.h`
- Purpose: common hardware map and driver state definition for both Classic and Pinnacle/Fiji variants.
- Important configuration: register offsets (`HP_*`), DSP message/command IDs (`HIMT_*`, `HDEX_*`), SRAM queue/data layout (`DAPQ_*`, `DARQ_*`, `DSPQ_*`), and DSP/host pointer conversion macros like `PCTODSP_BASED()`.
- Core struct: `struct snd_msnd` holds hardware resources (`io`, `irq`, `base`, mapped queue pointers), runtime PCM state (`playDMAPos`, `captureDMAPos`, period sizes/rates), bitflags (`F_*`), and attached ALSA substreams.
- Dependencies: ALSA PCM types and Linux types/spinlocks; variant-specific headers extend the SMA/register space definitions rather than this struct.
- Risks: many hard-coded MMIO offsets and bit meanings are ABI-critical; incorrect `PCTODSP_*` conversions or queue sizes would corrupt DSP-visible memory. The single struct serves both hardware families, so wrong `type`/header pairing would misinterpret SMA layout.
- Study notes: use this header as the map when reading queue setup, interrupt message decoding, and mixer register writes.

## `sources/bpf-next/sound/isa/msnd/msnd_classic.c`
- Purpose: build-time wrapper for the Classic/Monterey/Tahiti variant.
- Important symbol/configuration: defines `MSND_CLASSIC` and then includes [`msnd_pinnacle.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle.c), reusing the same implementation with variant-specific preprocessor branches.
- Integration role: produces a separate classic driver object without duplicating the main source.
- Dependencies: entirely dependent on the conditional compilation inside `msnd_pinnacle.c`.
- Risks: classic support quality is constrained by `#ifdef MSND_CLASSIC` paths embedded in code that is primarily written around Pinnacle/Fiji behavior.
- Study notes: any functional difference for Classic is not here; it is in the shared source and [`msnd_classic.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_classic.h).

## `sources/bpf-next/sound/isa/msnd/msnd_classic.h`
- Purpose: Classic-specific hardware definitions: I/O width, reset/block-select registers, queue sizes, SMA layout, firmware names, and branding.
- Important configuration: `DSP_NUMIO`, `HP_MEMM/HP_DSPR/HP_PROR/HP_BLKS`, `DAR_BUFF_SIZE`, `DSPQ_DATA_BUFF`, Classic SMA offsets like `SMA_wCurrMastVolLeft`, and firmware files `msndinit.bin` / `msndperm.bin`.
- Integration role: selected by `MSND_CLASSIC` paths in the shared driver to specialize probe/reset, memory banking, IRQ programming, and mixer/MMIO field layout.
- Dependencies: layered on top of the common command/message definitions from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: Classic and Pinnacle SMA layouts differ substantially; using the wrong header would write the wrong shared-memory fields. Several timings (`TIME_PRO_RESET_*`) are magic constants with no validation in this file.
- Study notes: compare against [`msnd_pinnacle.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h) to see which offsets are variant-sensitive.

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle.c`
- Purpose: main ISA/ISA-PnP driver for MultiSound Pinnacle/Fiji, also reused for Classic via preprocessor. It probes hardware, uploads DSP firmware, handles interrupts, exposes module parameters, and wires ALSA PCM/mixer/MIDI devices.
- Important symbols: `snd_msnd_interrupt()`, `snd_msnd_reset_dsp()`, `snd_msnd_init_sma()`, `upload_dsp_code()`, `snd_msnd_initialize()`, `snd_msnd_dsp_full_reset()`, `snd_msnd_attach()`, `snd_msnd_isa_probe()`, PnP detect/suspend/resume hooks.
- Dependencies: common runtime from [`msnd.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.c), variant register maps from `msnd_classic.h` or `msnd_pinnacle.h`, ALSA card/PCM/rawmidi APIs, Linux firmware loader, ISA and PnP frameworks.
- Integration role: owns device lifecycle. It requests I/O/MMIO/IRQ, initializes shared SRAM queues, decodes DSP messages into PCM period advancement, optionally configures extra logical devices (MPU/IDE/joystick on Pinnacle), and registers the ALSA card.
- Risks: firmware upload/reset path is timing-sensitive and retries via `snd_msnd_dsp_full_reset()` with only a coarse `nresets` guard; `snd_msnd_eval_dsp_msg()` directly calls `snd_pcm_period_elapsed()` from IRQ context based on DSP queue contents, so queue corruption propagates immediately into ALSA state. Non-PnP Pinnacle configuration writes device config registers directly and assumes readback works.
- Study notes: this file is the control-plane half of the driver; the data-plane queue ownership and PCM buffer format live in [`msnd.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.c), mixer programming in [`msnd_pinnacle_mixer.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle_mixer.c).

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h`
- Purpose: Pinnacle/Fiji-specific register, config-port, DSP message, SRAM queue, and SMA layout definitions.
- Important configuration: config-register indices (`IREG_*`), logical-device activation fields, DSP reset/block-select registers, Pinnacle DSPQ size/buffer location, and large SMA map including per-source pots, mixer levels, DAT fields, and play/record rate fields.
- Integration role: drives the Pinnacle code paths in probe/config/reset/mixer logic and supplies firmware names `pndspini.bin` / `pndsperm.bin`.
- Dependencies: consumed alongside common definitions in [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: this header encodes both PnP/config-port programming ABI and shared-memory ABI; errors here would break device bring-up or mixer/DSP coordination silently.
- Study notes: the large SMA block explains why `snd_msnd_init_sma()` and mixer setup differ between Pinnacle and Classic.

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle_mixer.c`
- Purpose: ALSA mixer/control implementation for the MSND driver, using shared-memory SMA fields and DSP AUX requests.
- Important symbols: `snd_msndmix_new()`, `snd_msndmix_setup()`, `snd_msndmix_force_recsrc()`, enum/mux handlers for `"Capture Source"`, and volume setters built around `update_volm`, `update_potm`, `update_pot`.
- Dependencies: `struct snd_msnd` flags and levels from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h), Pinnacle SMA offsets from [`msnd_pinnacle.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h), ALSA control core.
- Integration role: registered by `snd_msnd_attach()`, restores mixer state after DSP init/reset, and translates ALSA controls into a mix of direct shared-memory writes and DSP `HDEX_AUX_REQ` commands.
- Risks: `snd_msndmix_volume_put()` compares stored 16-bit level values against user percentages, so its `change` detection is logically wrong and may report changes inconsistently. Mixer writes assume SMA fields are valid for the current hardware type; mic control explicitly rejects Classic.
- Study notes: recsrc is represented as bitmask state (`MSND_MASK_*`) but exposed as a 2- or 3-state enumerated control depending on `F_HAVEDIGITAL`.

## `sources/bpf-next/sound/isa/opl3sa2.c`
- Purpose: ALSA ISA/PnP driver for Yamaha OPL3-SA2/SA3 compatible soundcards, combining WSS PCM, MPU-401, OPL3 synth, and chip-specific mixer/power management.
- Important symbols: `struct snd_opl3sa2`, low-level control-port accessors, `snd_opl3sa2_detect()`, `snd_opl3sa2_interrupt()`, mixer helpers (`snd_opl3sa2_get/put_single/double`), `snd_opl3sa2_probe()`, ISA and PnP probe paths.
- Important configuration: module params for control/WSS/FM/MIDI ports, IRQ, DMA, `opl3sa3_ymode`; register indices `OPL3SA2_*` and power states `OPL3SA2_PM_D0/D3`.
- Dependencies: ALSA WSS core, MPU401, OPL3, control/TLV APIs, ISA/PnP frameworks, Linux PM.
- Integration role: wraps the Yamaha control chip around generic WSS/OPL3/MPU building blocks, provides extra mixer controls and hardware-volume notifications, and restores chip register state on resume.
- Risks: the driver caches register state in `ctlregs` and uses it as truth for mixer get/put, so any hardware-side changes outside the driver are only partially visible. Detection relies on register write/readback heuristics and hard-coded resource assumptions.
- Study notes: the file is split cleanly into control-port abstraction, detection/init, ALSA mixer overlay, and bus-specific probe code.

## `sources/bpf-next/sound/isa/opti9xx/Makefile`
- Purpose: Kbuild manifest for OPTi ISA ALSA modules.
- Important configuration: composite object definitions `snd-opti92x-ad1848-y`, `snd-opti92x-cs4231-y`, `snd-opti93x-y`, `snd-miro-y`; top-level `obj-$(CONFIG_...)` bindings.
- Integration role: builds three thin variants from shared sources plus the separate `miro` driver.
- Dependencies: variant source reuse is done through preprocessor inclusion in `opti92x-cs4231.c` and `opti93x.c`.
- Risks: behavior differences between OPTi variants are compile-time, not runtime, so changes in shared source can affect multiple modules simultaneously.
- Study notes: this directory uses “wrapper file includes common C file” rather than separate library objects.

## `sources/bpf-next/sound/isa/opti9xx/miro.c`
- Purpose: ALSA driver for miroSOUND PCM1 pro / PCM12 / PCM20 Radio cards, combining OPTi9xx controller setup with a proprietary ACI control interface for mixer/radio/equalizer features.
- Important symbols: ACI transport (`aci_busy_wait()`, `snd_aci_cmd()`), mixer callbacks (`snd_miro_get/put_*`), OPTi MC accessors (`snd_miro_read/write`), detection (`snd_card_miro_detect()`, `snd_card_miro_aci_detect()`), configuration (`snd_miro_configure()`), and ISA/PnP probes.
- Dependencies: ALSA WSS, MPU401, OPL4, control/proc/info APIs, `sound/aci.h`, ISA/PnP resource helpers.
- Integration role: configures the OPTi MC registers for codec/MPU resources, exposes extra ACI-backed controls unavailable in generic OPTi drivers, and publishes a proc page summarizing detected model/firmware/resource data.
- Risks: `aci_device` is global/static, so the ACI layer is effectively singleton-scoped. ACI command transport is timeout-heavy and sleeps in progressively longer intervals; failures propagate into many mixer operations. Hardware support is intentionally narrow (`82C924`/`82C929`).
- Study notes: the file layers two control planes: OPTi MC registers for codec routing and ACI commands for higher-level mixer/device functions.

## `sources/bpf-next/sound/isa/opti9xx/opti92x-ad1848.c`
- Purpose: shared implementation for OPTi 82c92x/93x ALSA drivers, specialized at compile time for AD1848, CS4231, or OPTi93X variants.
- Important symbols: low-level MC register access (`snd_opti9xx_read/write`), `snd_opti9xx_configure()`, hardware detection (`snd_card_opti9xx_detect()` / PnP path), `snd_opti9xx_probe()`, suspend/resume, and OPTi93X-only mixer/interrupt code.
- Important configuration: preprocessor gates `CS4231` and `OPTi93X`; module params for WSS/MPU/FM ports, IRQ, DMA; per-chip passwords and MC base behavior.
- Dependencies: ALSA WSS, MPU401, OPL3/OPL4, ISA/PnP, optional PM; wrapper source files choose the compile-time flavor.
- Integration role: sets up OPTi MC registers, instantiates generic codec/synth/MIDI components, and optionally replaces standard WSS mixer controls with OPTi93X-specific ones.
- Risks: compile-time variant branching makes the file dense and easy to misread. Resource validity checks log warnings and sometimes continue, so partially invalid configurations may reach later failures. PnP resource interpretation includes chip-specific address fixups.
- Study notes: read together with the tiny wrapper files to know which code paths exist in each built module.

## `sources/bpf-next/sound/isa/opti9xx/opti92x-cs4231.c`
- Purpose: CS4231-flavored wrapper around the shared OPTi92x implementation.
- Important configuration: defines `CS4231` before including [`opti92x-ad1848.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/opti9xx/opti92x-ad1848.c).
- Integration role: switches the shared source to dual-DMA / CS4231 behavior and module description strings without duplicating logic.
- Dependencies: entirely compile-time reuse.
- Risks: any change in the shared file affects this variant and the AD1848 flavor differently depending on `#ifdef CS4231`.
- Study notes: no standalone runtime logic lives here.

## `sources/bpf-next/sound/isa/opti9xx/opti93x.c`
- Purpose: OPTi93X-flavored wrapper around the shared OPTi implementation.
- Important configuration: defines `OPTi93X` before including [`opti92x-ad1848.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/opti9xx/opti92x-ad1848.c).
- Integration role: enables the indirect-register access path, OPTi93X mixer replacement, dedicated interrupt handler, and variant-specific resource rules.
- Dependencies: same shared source as the 92x variants.
- Risks: the real driver behavior is mostly hidden in the included file; readers need the macro context to understand which branches compile.
- Study notes: this file exists purely to produce a separate module with different preprocessor state.

## `sources/bpf-next/sound/isa/sb/Makefile`
- Purpose: Kbuild manifest for ISA Sound Blaster-family ALSA components.
- Important configuration: object aggregates for `snd-sb-common`, `snd-sb8-dsp`, `snd-sb16-dsp`, `snd-sb16-csp`, `snd-sb8`, `snd-sb16`, `snd-sbawe`, `snd-emu8000-synth`, `snd-jazz16`; conditional addition of `snd-sb16-csp.o`.
- Integration role: expresses how EMU8000, Jazz16, and SB common pieces are packaged into modules.
- Dependencies: EMU8000 functionality is split between the card driver (`snd-sbawe`) and sequencer plugin (`snd-emu8000-synth`).
- Risks: CSP object inclusion depends on `CONFIG_SND_SB16_CSP=y`, which changes the linked contents of `snd-sb16` and `snd-sbawe`.
- Study notes: use this to understand why several EMU8000 source files are not standalone modules.

## `sources/bpf-next/sound/isa/sb/emu8000.c`
- Purpose: low-level EMU8000 hardware control: register I/O, initialization, DRAM sizing, FM/reverb/chorus/equalizer programming, and creation of mixer/seq integration state.
- Important symbols: exported register accessors `snd_emu8000_poke/peek`, DMA voice setup `snd_emu8000_dma_chan()`, startup sequence `snd_emu8000_init_hw()`, DRAM probe `size_dram()`, effect loaders/updaters, and `snd_emu8000_new()`.
- Dependencies: EMU8000 register macros from `sound/emu8000_reg.h`, ALSA control and sequencer device creation, user-memory copy helpers for custom effect uploads.
- Integration role: this is the base hardware library used by the AWE/EMU8000 synth, PCM emulation, and sample-loading code in sibling files.
- Risks: hardware init is full of magic constants and undocumented initialization arrays; DRAM sizing depends on alias-detection behavior and can be timing-sensitive. Several wait loops sleep until hardware bits clear and abort only on signals.
- Study notes: understand this file first if tracing any higher-level EMU8000 feature; nearly all siblings assume these registers and effect states are already initialized.

## `sources/bpf-next/sound/isa/sb/emu8000_callback.c`
- Purpose: EMU8000 backend implementation for the generic `snd_emux` synthesizer engine.
- Important symbols: operator table `emu8000_ops`, voice allocator `get_voice()`, lifecycle hooks `start_voice()`, `trigger_voice()`, `release_voice()`, `terminate_voice()`, realtime updates (`set_pitch`, `set_volume`, etc.), GS sysex handling, and optional OSS ioctl bridge.
- Dependencies: generic EMUX voice/sample infrastructure, low-level EMU8000 register writers from [`emu8000.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000.c), MIDI controller constants.
- Integration role: translates sequencer voice events and soundfont parameters into concrete EMU8000 channel programming.
- Risks: voice stealing is heuristic and can cut active notes; state decisions mix software voice state with live register reads (`CVCF`, `CCCA`), so desync could mis-prioritize channels. The FX loader skips a fixed 16-byte header without validating file structure beyond type/mode dispatch.
- Study notes: this is the runtime note engine; sample storage and raw hardware init are elsewhere.

## `sources/bpf-next/sound/isa/sb/emu8000_local.h`
- Purpose: local header tying the EMU8000 source set together.
- Important content: forward declarations for sample management, EMUX ops setup, and PCM emulation; includes shared EMU8000 and ALSA core headers.
- Integration role: internal contract across `emu8000_callback.c`, `emu8000_patch.c`, `emu8000_pcm.c`, and `emu8000_synth.c`.
- Dependencies: `sound/emu8000.h` and `sound/emu8000_reg.h`.
- Risks: minimal by itself; correctness depends on these declarations matching the sibling implementations.
- Study notes: use it as the index of the EMU8000 subcomponents.

## `sources/bpf-next/sound/isa/sb/emu8000_patch.c`
- Purpose: soundfont sample upload/free/reset support for EMU8000 DRAM.
- Important symbols: `snd_emu8000_sample_new()`, `snd_emu8000_sample_free()`, `snd_emu8000_sample_reset()`, DMA-open/close helpers, sample format conversion in `read_word()`, and module param `emu8000_reset_addr`.
- Dependencies: EMUX sample allocator (`snd_util_mem_alloc/free`), EMU8000 DMA helpers, user-copy/access APIs.
- Integration role: callback layer used by the generic EMUX soundfont engine to materialize samples into on-card DRAM, including loop transformation for bidirectional/reverse loops and optional blank-loop padding.
- Risks: uploads can be slow and interruptible; the code intentionally reschedules in the copy loop. The optional `emu8000_reset_addr` workaround exists because autoincrement writes are unreliable on some hardware, implying hardware fragility. Address/loop fields are mutated in-place after upload.
- Study notes: the DRAM address space is word-based, while soundfont metadata and allocator offsets are byte-based; most of the bookkeeping is conversion and loop-shape repair.

## `sources/bpf-next/sound/isa/sb/emu8000_pcm.c`
- Purpose: software PCM playback emulation backed by EMU8000 wavetable DRAM and voices.
- Important symbols: `struct snd_emu8k_pcm`, DRAM reservation helpers, timer-based period engine `emu8k_pcm_timer_func()`, PCM ops (`open`, `hw_params`, `prepare`, `trigger`, `pointer`, `copy`, `fill_silence`), and `snd_emu8000_pcm_new()`.
- Dependencies: low-level EMU8000 register API, EMUX voice locking, ALSA PCM core, `snd_util_mem_alloc` for DRAM-backed buffers.
- Integration role: exposes a playback-only PCM device on top of wavetable hardware for cards with EMU8000 RAM, separate from the sequencer synth path.
- Risks: period advancement is timer-polled (`jiffies + 1`), not interrupt-driven, so timing accuracy depends on HZ and scheduling latency. Data movement directly writes EMU8000 DRAM from copy callbacks and may return `-EAGAIN` on pending signals. DRAM/voice reservation is global within the chip and can contend with synth use.
- Study notes: interleaved mode uses left/right DMA channels; the optional non-interleaved path is compiled out by default and explicitly described as problematic.

## `sources/bpf-next/sound/isa/sb/emu8000_synth.c`
- Purpose: sequencer-device glue that instantiates the EMU8000 synth backend and optional PCM device.
- Important symbols: `snd_emu8000_probe()`, `snd_emu8000_remove()`, `emu8000_driver`.
- Dependencies: EMUX core, EMU8000 hardware state from [`emu8000.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000.c), local helpers from [`emu8000_local.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000_local.h).
- Integration role: when the sequencer device is created, it allocates `snd_emux`, attaches the EMU8000 operator table, builds the sample-memory allocator, registers MIDI/seq ports, and creates PCM device 1 if DRAM is present.
- Risks: assumes a single synth instance per `snd_emu8000`; if `memhdr` is already initialized it logs and frees it, indicating defensive handling of unexpected reentry rather than clean multi-init support.
- Study notes: this is the top of the EMU8000 synth stack; all other EMU8000 files are support layers below it.

## `sources/bpf-next/sound/isa/sb/jazz16.c`
- Purpose: ALSA ISA driver for Media Vision Jazz16 cards, built around SB8 DSP compatibility plus board-specific configuration commands.
- Important symbols: `jazz16_configure_ports()`, `jazz16_detect_board()`, `jazz16_configure_board()`, `snd_jazz16_match()/probe()`, suspend/resume hooks.
- Important configuration: module params for SB base, MPU port/IRQ, 8-bit and 16-bit DMA; board/DSP commands like `SB_DSP_GET_JAZZ_BRD_REV` and `SB_JAZZ16_SET_DMAINTR`.
- Dependencies: ALSA SB DSP/mixer APIs, MPU401, OPL3, ISA legacy resource helpers.
- Integration role: probes/configures the Jazz16 board, instantiates SB8 PCM+mixer, optional OPL3, and optional MPU-401, then registers the card.
- Risks: probe logic temporarily pokes global port `0x201` to reconfigure board ports, which is intrusive and timing-based. `snd_sbdsp_create()` is called with `irq[dev]`, `dma8[dev]`, `dma16[dev]` rather than the auto-resolved `xirq`/`xdma*`, so auto-allocation and actual create-time parameters need careful review.
- Study notes: this is not a generic SB driver; the Jazz16-specific pre-probe configuration is the main distinction.
