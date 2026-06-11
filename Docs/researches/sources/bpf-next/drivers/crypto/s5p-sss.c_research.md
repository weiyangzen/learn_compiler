# Research: sources/bpf-next/drivers/crypto/s5p-sss.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/s5p-sss.c`
- Purpose: Samsung S5PV210/Exynos Security SubSystem driver implementing AES skcipher offload plus optional SHA1/MD5/SHA256 ahash offload.
- Important symbols: `struct s5p_aes_dev` is the central device state for both AES and hash; `s5p_aes_interrupt()` advances DMA scatterlists and triggers tasklets; `s5p_hash_handle_queue()` and `s5p_hash_tasklet_cb()` implement the async hash queue/state machine; `s5p_aes_crypt_start()` programs AES registers and starts DMA.
- Configuration/platform data: `samsung_aes_variant` supplies AES/HASH register offsets and clock names; OF matches three compatibles with different offsets; `pdata->use_hash` is conditionally enabled and can be disabled if the expanded resource mapping fails.
- Dependencies: extensive use of kernel crypto API, DMA mapping, tasklets, spinlocks, OF/platform resources, clocks, and low-level register access macros for feed control, AES, and HASH blocks.
- Integration role: this is a full platform driver, not just an algorithm module. It probes hardware, registers `ecb/cbc/ctr(aes)` skciphers and `sha1/md5/sha256` ahashes, manages clocks/IRQs, and multiplexes one device-wide queue per function block.
- Risks: the driver is effectively singleton via global `s5p_dev`; async behavior is split between IRQ context and tasklets with several bitflag transitions, so race analysis matters; many unaligned/hash edge cases are handled by copying/allocating temporary SGs, which raises lifetime and cleanup sensitivity.
- Study notes: AES path prefers SG copies for alignment rather than software fallback, while hash path has a software fallback only for small/final-only workloads; good areas to trace are `s5p_hash_prepare_request()` for block buffering and `s5p_aes_interrupt()` for DMA progression semantics.
