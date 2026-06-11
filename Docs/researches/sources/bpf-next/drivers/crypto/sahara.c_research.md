# Research: sources/bpf-next/drivers/crypto/sahara.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/sahara.c`
- Purpose: Freescale/NXP SAHARA accelerator driver for AES ECB/CBC and SHA1/SHA256 hashing using the crypto engine framework and hardware descriptor chains.
- Important symbols: `sahara_hw_desc` and `sahara_hw_link` model the HW descriptor/link DMA format; `sahara_hw_descriptor_create()` builds AES key/data descriptor chains; `sahara_sha_prepare_request()` buffers partial blocks across updates; `sahara_do_one_request()` dispatches either AES or hash through one engine worker.
- Configuration/registration: registers two AES skciphers and SHA1 always, SHA256 only on version > 3; OF matches `fsl,imx53-sahara` and `fsl,imx27-sahara`; probe validates hardware version from `SAHARA_REG_VERSION`.
- Dependencies: crypto engine, DMA mapping/coherent allocations, clocks, IRQs, SG helpers, and many SAHARA-specific register/header bit encodings defined locally.
- Integration role: full platform driver that allocates coherent descriptor/key/IV/context/link memory, starts a crypto engine, and exposes algorithms to the kernel crypto API.
- Risks: AES HW support is effectively limited to 128-bit keys; 192/256-bit keys force fallback; synchronous waiting on completion with fixed timeout dominates both AES and SHA paths; SHA state export/import is raw request-context memcpy, so structure layout stability matters.
- Study notes: descriptor construction is the main thing to understand here. AES uses one descriptor for key/IV setup and one for linked data buffers; SHA uses saved context chaining to support incremental hashing.
