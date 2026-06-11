## `sources/bpf-next/sound/pci/nm256/nm256.c`
Purpose: ALSA PCI driver for NeoMagic NM256AV/ZX/XL+ audio devices. It maps video RAM as the PCM DMA/ring buffer, maps a second MMIO region for control/mixer registers, exposes one playback and one capture PCM stream, and wires an AC97 mixer with several laptop-specific reset quirks.

Important symbols/configuration:
- Module params: `playback_bufsize`, `capture_bufsize`, `force_ac97`, `buffer_top`, `use_cache`, `vaio_hack`, `reset_workaround`, `reset_workaround_2`, plus legacy `enable`. Several are global mutable settings, not per-device.
- Core state:
  - `struct nm256_stream`: per-stream buffer offsets, DMA geometry, runtime state (`running`, `suspended`, `cur_period`, `shift`).
  - `struct nm256`: card-wide MMIO mappings, buffer layout, IRQ bookkeeping, AC97 cache, PCM handle, PCI device, spinlock/mutex.
- Hardware register/constants:
  - Separate interrupt/mixer definitions for AV vs ZX (`NM_*` vs `NM2_*`).
  - Playback/record register blocks, rate bits, watermark/current-pointer registers.
  - Buffer/coefficient sizing constants and BIOS signature constants for locating usable VRAM.
- Included data dependency: `#include "nm256_coef.c"` provides coefficient tables and `coefficient_sizes`, used for sample-rate programming.

Dependencies:
- Linux kernel PCI/MMIO/IRQ/PM APIs: `pcim_enable_device`, `pcim_request_all_regions`, `devm_ioremap`, `request_irq`, `free_irq`, `DEFINE_SIMPLE_DEV_PM_OPS`.
- ALSA core/PCM/AC97 APIs: `snd_devm_card_new`, `snd_pcm_new`, `snd_pcm_set_ops`, `snd_pcm_period_elapsed`, `snd_ac97_bus`, `snd_ac97_mixer`, suspend/resume helpers.
- Locking primitives: `spinlock_t reg_lock` for register/interrupt paths, `mutex irq_mutex` for lazy IRQ acquisition/release.

Integration role:
- PCI entrypoint is `snd_nm256_probe`, registered via `module_pci_driver(nm256_driver)`.
- Probe flow:
  1. Apply denylist/reset quirks from `nm256_quirks`.
  2. Allocate `snd_card` and choose driver string from PCI ID.
  3. Normalize global buffer-size params and optional `vaio_hack`.
  4. `snd_nm256_create` maps MMIO, detects AV vs ZX behavior, computes VRAM buffer placement, initializes hardware.
  5. `snd_nm256_pcm` exposes one playback and one capture device.
  6. `snd_nm256_mixer` installs a write-mostly AC97 mixer with cached register values.
- Runtime PCM flow:
  - `open` lazily acquires the shared IRQ and binds a preallocated MMIO buffer to ALSA runtime.
  - `prepare` computes DMA/period geometry and programs rate/format via `snd_nm256_set_format`.
  - `trigger` starts/stops engines by writing buffer boundaries and enable bits.
  - Interrupt handlers acknowledge device interrupts, call `snd_pcm_period_elapsed`, then advance watermark registers.

Risks and sharp edges:
- Buffer placement is fragile: audio buffers live inside video RAM, with fallback/end-point discovery via BIOS signature (`snd_nm256_peek_for_sig`). Wrong `buffer_top` or bad signature data can overlap framebuffer memory.
- Global quirk/module state can bleed across devices: `reset_workaround`, `reset_workaround_2`, `playback_bufsize`, `capture_bufsize`, and `buffer_top` are mutated in probe and reused globally.
- AC97 reads are intentionally fake/cached (`snd_nm256_ac97_read` only returns cached init-listed registers). Anything expecting true hardware readback would not work here.
- `snd_nm256_load_coefficient` refuses to program coefficients if the engine is already enabled; format changes depend on correct prepare/trigger ordering.
- Interrupt storm handling is crude: `snd_nm256_intr_check` counts non-owned IRQs and forcibly stops active engines after 1000 bogus hits.
- `card->longname` uses `chip->irq` before any stream open; because IRQ acquisition is lazy, the recorded IRQ may remain `-1` even though `pci->irq` is valid.

Study notes:
- The key device model is “preallocated MMIO buffer + watermark-driven period interrupts,” not standard bus-master DMA.
- Sample-rate setup is split across two mechanisms: register rate bits plus upload/selection of proprietary coefficient tables.
- AV and ZX differ mainly in interrupt width/bit layout and mixer-ready status register location; the rest of the PCM/control flow is shared.
- Suspend/resume restores mixer state and reprograms stream format only for streams marked `suspended`; it does not restart running streams directly.
