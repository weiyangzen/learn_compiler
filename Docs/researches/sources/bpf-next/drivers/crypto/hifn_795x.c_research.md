# Research: sources/bpf-next/drivers/crypto/hifn_795x.c

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hifn_795x.c`
- Purpose: full PCI driver for HIFN 7955/7956 crypto accelerators. It owns device bring-up, descriptor-ring DMA, IRQ/tasklet/workqueue servicing, Linux crypto skcipher registration, and optional hardware RNG registration.
- Important symbols/config:
  - `hifn_pll_ref` module param selects PLL source/frequency (`ext`/`pci`, optional MHz suffix).
  - Core state is in `struct hifn_device`, `struct hifn_dma`, `struct hifn_context`, and `struct hifn_request_context`.
  - Ring sizing and ABI-like hardware layout are hard-coded by many `HIFN_*` register/descriptor constants and fixed ring sizes (`HIFN_D_*_RSIZE`).
  - Supported skciphers come from `hifn_alg_templates`: AES/DES/3DES in ECB/CBC only.
- Dependencies:
  - Linux PCI/MMIO/DMA APIs, tasklets/workqueues/IRQs, crypto skcipher internals, DES key validators, optional `hwrng`.
  - Hardware-facing logic depends on 32-bit DMA (`dma_set_mask(...32)`), little-endian descriptor encoding, and fixed BAR layout.
- Integration role:
  - `hifn_probe()` maps BARs, allocates coherent ring memory, requests IRQ, starts the chip, registers RNG/algs, and schedules watchdog work.
  - Request path is `hifn_setup_crypto*()` -> `hifn_setup_session()` -> descriptor programming -> interrupt/tasklet completion -> `skcipher_request_complete()`.
  - `hifn_work()` is a recovery/watchdog loop that disables idle DMA rings and force-resets on repeated lack of forward progress.
- Risks:
  - Source/destination pages are DMA-mapped in `hifn_setup_src_desc()` / `hifn_setup_dst_desc()` but no visible unmap path exists in completion/reset paths; that is a strong lifetime/leak/cache-coherency risk.
  - Misaligned destination handling can hit an explicit `BUG()` path in `hifn_cipher_walk()`.
  - The driver exposes many hardware “magic” constants (`0x10342`, unlock sequence, PLL assumptions) with limited documentation.
  - Queue/ring accounting is manual and spread across IRQ/tasklet/workqueue code, so reset races or bookkeeping drift are worth studying.
- Study notes:
  - Good entry points: `hifn_start_device()`, `hifn_init_registers()`, `hifn_setup_dma()`, `hifn_interrupt()`, `hifn_clear_rings()`.
  - The public key/RNG block is initialized in `hifn_init_pubrng()`, but this file only exposes RNG; public-key ops are not wired into the crypto API here.
