## `sources/bpf-next/sound/pci/emu10k1/emupcm.c`

- Purpose: ALSA PCM implementation for EMU10K1-family devices, covering standard playback/capture, EFX multichannel playback/capture, MIC capture, and FX8010/TRAM-backed playback paths.
- Important symbols:
  - `snd_emu10k1_playback_*`, `snd_emu10k1_capture_*`, `snd_emu10k1_efx_playback_*` implement ALSA `snd_pcm_ops`.
  - `snd_emu10k1_pcm_channel_alloc()` allocates core voices plus an `extra` IRQ voice used to emulate arbitrary period counts because hardware loop IRQs are limited.
  - `snd_emu10k1_pcm_init_voice()`/`_voices()` program voice registers, routing, send amounts, interpolation ROM selection, and silence mappings.
  - `snd_emu10k1_fx8010_*` implements indirect/TRAM playback using DSP GPRs and IRQ handlers.
  - Static HW descriptions (`snd_emu10k1_playback`, `snd_emu10k1_capture`, `snd_emu10k1_capture_efx`, `snd_emu10k1_efx_playback`) define exposed ALSA capabilities.
- Dependencies/configuration:
  - Heavy reliance on `snd_emu10k1_ptr_*`, `snd_emu10k1_voice_*`, `snd_pcm_lib_*`, FX8010 helpers, and many register/bit macros from `sound/emu10k1.h`.
  - Behavior is variant-sensitive: `emu->audigy`, `emu->card_capabilities->emu_model`, `emu->emu1010.word_clock`, and `emu->iommu_workaround` change rate constraints, routing, voice setup, and DMA sizing.
- Integration role:
  - Bridges ALSA PCM runtime state to EMU hardware voices, DMA/PTB mappings, interrupt delivery, and mixer controls.
  - Registers multiple PCM devices via `snd_emu10k1_pcm()`, `_pcm_multi()`, `_pcm_mic()`, `_pcm_efx()`.
- Risks:
  - Timing-sensitive playback start logic depends on cache/interpolator compensation and synchronized loop-stop release; failures can return `-EAGAIN`/`-EIO`.
  - Capture buffer size encoding is table-driven and asserts on unexpected sizes.
  - State is split across runtime, `epcm`, mixer structs, and global interrupt callbacks; close/open ordering errors would be easy to introduce.
- Study notes: focus on `extra` voice period IRQ design, the `resume_pos`/cache compensation math in pointer+trigger paths, and the separate Sound Blaster vs E-MU handling branches.

## `sources/bpf-next/sound/pci/emu10k1/emuproc.c`

- Purpose: exposes driver/hardware state through `/proc/asound`, including routing, S/PDIF status, DSP code/data dumps, voice usage, and debug register access.
- Important symbols:
  - `snd_emu10k1_proc_read()` prints card type, TRAM sizes, FX send routing/amounts, I/O channel naming, and EFX capture source mapping.
  - `snd_emu10k1_proc_spdif_read()` and `_proc_spdif_status()` decode S/PDIF receiver status for SB/Audigy and FPGA-based E-MU cards.
  - `snd_emu10k1_proc_acode_read()` disassembles FX8010 microcode using `disasm_*_reg()`.
  - `snd_emu10k1_fx8010_read()` exposes raw GPR/TRAM/code register windows as binary proc files.
  - `snd_emu10k1_proc_init()` creates the proc entries.
- Dependencies/configuration:
  - Depends on register accessors (`snd_emu10k1_ptr_read`, `snd_emu10k1_efx_read`, `snd_emu1010_fpga_*`) and many card capability flags.
  - `CONFIG_SND_DEBUG` gates extra mutable proc nodes for raw IO/PTR register inspection and FPGA route dumps.
- Integration role:
  - Diagnostic surface for developers/users to inspect live DSP routing, clocking, capture masks, and resource allocation without changing runtime behavior.
- Risks:
  - Debug write handlers can directly modify IO and PTR registers; they are powerful and unsafe outside expert use.
  - Disassembly/rendering logic is tied to precise register maps for SB Live/Audigy; map drift would produce misleading output.
- Study notes: the proc output mirrors several runtime control concepts from `emupcm.c` and `io.c`; useful cross-reference for understanding FX bus naming and capture masks.

## `sources/bpf-next/sound/pci/emu10k1/io.c`

- Purpose: low-level MMIO/PIO register access and hardware control helpers for EMU10K1, Audigy, P17V, and E-MU FPGA features.
- Important symbols:
  - `snd_emu10k1_ptr_read/write/write_multiple()` and `snd_emu10k1_ptr20_read/write()` are the core register access primitives.
  - `snd_emu10k1_spi_write()` and `snd_emu10k1_i2c_write()` drive codec-side control buses on supported chips.
  - `snd_emu1010_fpga_*()` and `snd_emu1010_update_clock()` manage FPGA registers, link routing, raw rate reads, and dock LEDs.
  - Interrupt helpers: `snd_emu10k1_intr_enable/disable`, `snd_emu10k1_voice_intr_*`, `snd_emu10k1_voice_set/clear_loop_stop_multiple*`.
  - `snd_emu10k1_ac97_read/write()` expose AC97 register access.
- Dependencies/configuration:
  - Uses spinlocks (`emu_lock`, `spi_lock`, `i2c_lock`) and FPGA mutex discipline.
  - Address validity differs between Audigy and non-Audigy through `A_PTR_ADDRESS_MASK` vs `PTR_ADDRESS_MASK`.
  - P17V and EMU1010 branches depend on headers `p17v.h` and E-MU register macros in the main hardware header.
- Integration role:
  - Foundational access layer used by nearly every other EMU10K1 source file in this subset.
- Risks:
  - Many routines are timing-sensitive (`udelay`, polling loops, atomic loop-stop release) and interact directly with hardware side effects.
  - `snd_emu10k1_voice_clear_loop_stop_multiple_atomic()` deliberately blocks with IRQs disabled for reliability.
  - FPGA reads can themselves trigger IRQ-related side effects per comment.
- Study notes: treat this file as the hardware contract layer; understanding PTR/PTR2 access and loop-stop synchronization is key before reading PCM or IRQ code.

## `sources/bpf-next/sound/pci/emu10k1/irq.c`

- Purpose: top-level interrupt dispatcher for EMU10K1-family devices.
- Important symbols:
  - `snd_emu10k1_interrupt()` loops on `IPR`, decodes pending bits, invokes registered subsystem callbacks, disables orphaned interrupt sources, and ACKs `orig_status`.
  - Handles voice loop/half-loop IRQs by reading `CLIP*`/`HLIP*`, dispatching per-voice handlers, and ACKing or disabling voices.
  - Also routes ADC/MIC/EFX capture, MIDI/MIDI2, timer, S/PDIF status, DSP, P16V, and GPIO interrupts.
- Dependencies/configuration:
  - Depends on callback pointers populated elsewhere (`capture_interrupt`, `midi.interrupt`, `p16v_interrupt`, etc.).
  - Uses `snd_emu10k1_ptr_read()` for voice interrupt pending masks.
- Integration role:
  - Central fan-out point connecting hardware IRQ status to PCM/timer/MIDI/DSP subsystems.
- Risks:
  - 1000-iteration timeout guards against IRQ storms or stuck status bits.
  - Unhandled status bits are logged but still ACKed wholesale; debugging unexpected hardware states depends on these logs.
- Study notes: cross-reference with `emupcm.c`, `timer.c`, and `p16v.c` to see where callback pointers are installed and what each interrupt path expects.

## `sources/bpf-next/sound/pci/emu10k1/memory.c`

- Purpose: manages EMU10K1 PTB/page-table-backed memory for PCM DMA mapping and synth/sample storage.
- Important symbols:
  - PTB helpers: `set_ptb_entry`, `set_silent_ptb`, `map_memblk()`, `unmap_memblk()`, `snd_emu10k1_memblk_map()`.
  - PCM DMA path: `snd_emu10k1_alloc_pages()`, `snd_emu10k1_free_pages()`, `snd_emu10k1_alloc_pages_maybe_wider()`.
  - Synth path: `snd_emu10k1_synth_alloc/free`, `snd_emu10k1_synth_memset`, `snd_emu10k1_synth_copy_from_user`.
  - Internal allocators track `first_page`, `last_page`, `pages`, `mapped_page`, and LRU-like mapped order.
- Dependencies/configuration:
  - Depends on ALSA util memory headers (`snd_util_memhdr`/`memblk`), DMA helpers, `emu->page_addr_table/page_ptr_table`, and `emu->silent_page`.
  - `emu->address_mode`, `PAGE_SIZE`, and `emu->iommu_workaround` change PTB geometry and allocation sizing.
- Integration role:
  - Supplies the page-mapped backing store used by PCM playback in `emupcm.c` and synth/sample users elsewhere.
- Risks:
  - Mapping may evict older unlocked blocks; callers rely on `map_locked` to prevent active PCM regions from being reclaimed.
  - IOMMU workaround widens allocations and requires sync with free logic; comments explicitly warn about this coupling.
  - Partial-page synth copy/memset code is page-walk based and sensitive to offset calculations.
- Study notes: understand the distinction between ALSA DMA buffers and EMU PTB mappings; this file translates between them.

## `sources/bpf-next/sound/pci/emu10k1/p16v.c`

- Purpose: PCM, mixer, interrupt, and PM support for Audigy2-era P16V/CA0151 high-definition playback/capture block.
- Important symbols:
  - `snd_p16v_pcm_prepare_playback/capture()` program rate, DMA buffer/list registers, and period tables.
  - `snd_p16v_pcm_trigger_playback/capture()` manipulates `BASIC_INTERRUPT` and `INTE2` bits to start/stop DMA.
  - `snd_p16v_interrupt()` handles `IPR2` playback/capture period IRQs.
  - Mixer controls: `snd_p16v_volume_*`, `snd_p16v_capture_source_*`, `snd_p16v_capture_channel_*`, registered by `snd_p16v_mixer()`.
  - `snd_p16v_pcm()` creates the ALSA PCM device and installs `emu->p16v_interrupt`.
- Dependencies/configuration:
  - Uses PTR2 register space via `snd_emu10k1_ptr20_*`, plus some core PTR writes such as `A_SPDIF_SAMPLERATE` and `A_I2S_CAPTURE_RATE`.
  - Register meanings come from `p16v.h`.
- Integration role:
  - Extends the EMU10K1/Audigy driver with separate HD-style 8-channel playback and stereo capture hardware distinct from regular EMU voices.
- Risks:
  - The period table layout is written into a shared card buffer with only comments noting missing bounds checks.
  - Runtime `private_data` is reused as a running flag, which is functional but fragile/confusing.
  - Interrupt handling is narrow and assumes single playback/capture substreams in fixed places.
- Study notes: this path is largely separate from `emupcm.c`; read it as a standalone engine layered onto the same card object and IRQ dispatcher.

## `sources/bpf-next/sound/pci/emu10k1/p16v.h`

- Purpose: register map and bitfield documentation for the Audigy2 P16V PTR2/DATA2 register bank.
- Important symbols/configuration:
  - DMA/period engine registers: `PLAYBACK_LIST_ADDR/SIZE/PTR`, `PLAYBACK_DMA_ADDR`, `CAPTURE_DMA_ADDR`, `CAPTURE_BUFFER_SIZE`, `CAPTURE_POINTER`.
  - Routing/control registers: `CAPTURE_P16V_SOURCE`, `BASIC_INTERRUPT`, `SRCSel`, `SRC48_ENABLE`, `SRCMULTI_ENABLE`, `AUDIO_OUT_ENABLE`.
  - Volume/SPDIF-related registers: `PLAYBACK_VOLUME_MIXER*`, `PLAYBACK_SPDIF_*`, `CAPTURE_SPDIF_*`.
- Dependencies/integration:
  - Used directly by `p16v.c` and indirectly by diagnostic code.
  - Comments encode hardware behavior assumptions not expressed elsewhere.
- Risks:
  - Many comments indicate experimentally derived semantics (“not used”, “not tested”, “writing 0xffffffff hangs the PC”), so consumers should treat the map as partially empirical.
- Study notes: this header is the authoritative local reference for the P16V-specific numeric register constants used in `p16v.c`.

## `sources/bpf-next/sound/pci/emu10k1/p17v.h`

- Purpose: register and bitfield definitions for the P17V/Tina register set accessed via PTR2/DATA2.
- Important symbols/configuration:
  - Bus/control registers: `P17V_SPI`, `P17V_I2C_ADDR`, `P17V_I2C_0/1`.
  - I2C helper masks/constants for the ADC path: `I2C_A_ADC_*`, `I2C_D_ADC_*`, `ADC_*`.
  - Audio/capture/mixer registers such as `P17V_START_AUDIO`, `P17V_CAPTURE_FIFO_*`, `P17V_MIXER_*`, `P17V_AUDIO_OUT_ENABLE`.
- Dependencies/integration:
  - Used by `io.c` for SPI/I2C transactions and P17V-side control; no implementation here.
- Risks:
  - Semantics are register-level only; several fields remain undocumented or partially explained in comments.
- Study notes: primarily a companion constants file for `snd_emu10k1_spi_write()` and `snd_emu10k1_i2c_write()`.

## `sources/bpf-next/sound/pci/emu10k1/timer.c`

- Purpose: ALSA timer device implementation backed by the EMU10K1 interval timer.
- Important symbols:
  - `snd_emu10k1_timer_start/stop()` enable `INTE_INTERVALTIMERENB` and program the `TIMER` register.
  - `snd_emu10k1_timer_c_resolution()` and `_precise_resolution()` report sample-clock-derived resolution, including E-MU 44.1 kHz handling.
  - `snd_emu10k1_timer()` creates and registers the timer object on the card.
- Dependencies/configuration:
  - Uses core interrupt enable/disable helpers and card clock state from `emu->emu1010.word_clock`.
- Integration role:
  - Supplies an ALSA timer source; actual interrupt delivery is handled in `irq.c`.
- Risks:
  - Minimum delay is clamped to 5 ticks; callers asking for smaller periods silently get coarser scheduling.
- Study notes: compact file; main interest is that timer resolution follows the effective word clock on E-MU hardware.

## `sources/bpf-next/sound/pci/emu10k1/tina2.h`

- Purpose: minimal register definition for the Tina2 notebook variant.
- Important symbols/configuration:
  - `TINA2_VOLUME` documents a playback attenuation register apparently needed to avoid 12 dB overdrive/distortion.
- Dependencies/integration:
  - No direct use in the provided subset, but clearly intended for variant-specific output attenuation handling.
- Risks:
  - Comment notes Windows uses another attenuation path; current knowledge appears incomplete.
- Study notes: tiny but useful clue that notebook Tina2 hardware needs special gain handling.

## `sources/bpf-next/sound/pci/emu10k1/voice.c`

- Purpose: voice allocator/free logic for EMU10K1 hardware channels.
- Important symbols:
  - `voice_alloc()` implements round-robin allocation starting from `emu->next_free_voice`, with even/odd alignment for multi-voice stereo groups.
  - `snd_emu10k1_voice_alloc()` allocates `channels` groups of `count` voices, optionally reclaiming synth voices through `emu->get_synth_voice`.
  - `voice_free()` and `snd_emu10k1_voice_free()` reset dirty voices via `snd_emu10k1_voice_init()` and clear ownership metadata.
- Dependencies/configuration:
  - Uses `voice_lock`, `NUM_G`, voice `use` types, and optional synth voice stealing callback.
- Integration role:
  - Shared allocator used by PCM and synth/DSP paths to reserve hardware voice slots safely.
- Risks:
  - Allocation failure unwinds partially allocated groups; callers must expect sparse failure behavior under pressure.
  - `last` flag drives multi-voice free iteration; corrupt grouping metadata would break cleanup.
- Study notes: simple but central; read before following playback/EFX voice setup in `emupcm.c`.

## `sources/bpf-next/sound/pci/ens1370.c`

- Purpose: full ALSA PCI driver body for Ensoniq AudioPCI ES1370/ES1371-family chips, parameterized by `CHIP1371`.
- Important symbols:
  - Probe/lifecycle: `snd_ensoniq_create()`, `snd_audiopci_interrupt()`, `__snd_audiopci_probe()`, PM suspend/resume.
  - PCM: `snd_ensoniq_*_prepare/open/close/pointer`, shared `snd_ensoniq_trigger()`, `snd_ensoniq_pcm()`/`pcm2()`.
  - Codec paths split by chip family: ES1370 AK4531 helpers vs ES1371 AC97 + SRC helpers (`snd_es1371_src_*`, `snd_es1371_codec_*`, rate programming).
  - MIDI/UART support: `snd_ensoniq_midi_*`.
  - Mixer/proc/gameport support are included in the same translation unit.
- Dependencies/configuration:
  - Extensive compile-time branching on `CHIP1370`/`CHIP1371`, optional `SUPPORT_JOYSTICK`, and PM.
  - Module params (`index`, `id`, `enable`, `spdif`, `lineio`, joystick options) shape runtime device configuration.
  - Uses ALSA AC97/AK4531, rawmidi, gameport, PCI managed resource APIs.
- Integration role:
  - This is the main driver implementation; `ens1371.c` just reuses it with `CHIP1371` defined.
- Risks:
  - Shared source for two chip families increases macro/branch complexity and makes behavior highly configuration-dependent.
  - SRC/codec access sequences are timing- and state-sensitive; comments warn about lockups if SRC is misprogrammed.
  - Interrupt handler briefly disables serial IRQ enables before calling `snd_pcm_period_elapsed()`, so ordering matters.
- Study notes: treat as two related drivers in one file; first identify the `#ifdef CHIP1370/CHIP1371` split, then follow common PCM/MIDI/interrupt flow.

## `sources/bpf-next/sound/pci/ens1371.c`

- Purpose: tiny wrapper translation unit selecting the ES1371/CT5880/EV1938 build of the shared Ensoniq driver.
- Important symbols/configuration:
  - `#define CHIP1371`
  - `#include "ens1370.c"`
- Dependencies/integration:
  - Entire behavior comes from `ens1370.c` under `CHIP1371` conditionals.
- Risks:
  - Any change in `ens1370.c` affects both ES1370 and ES1371 builds; this file provides no isolation.
- Study notes: the important fact is architectural, not algorithmic: chip-family specialization is done by preprocessor inclusion rather than separate implementations.
