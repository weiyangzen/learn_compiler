# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.c`
Purpose: Linux crypto API frontend for the VF datapath. It implements skcipher and AEAD algorithms, key setup, request marshaling into CPT request format, fallback software paths, completion callbacks, and global algorithm registration across VF devices.

Important symbols/configuration: crypto constants for GCM/HMAC sizes, device-selection table `se_devices`, request builders (`create_ctx_hdr`, `create_aead_ctx_hdr`, `create_*_input/output_list`), fallback helpers, callbacks `otx2_cpt_skcipher_callback` / `otx2_cpt_aead_callback`, algorithm tables `otx2_cpt_skciphers[]` and `otx2_cpt_aeads[]`, and registration entrypoints `otx2_cpt_crypto_init/exit`.

Dependencies: kernel crypto APIs, scatterwalk helpers, request-manager APIs, CN10K context helpers from `cn10k_cpt.h`, and VF request submission via `otx2_cpt_do_request()`.

Integration role: this is the software-to-hardware translation layer used by kernel consumers. It turns crypto API requests into CPT DMA/SG commands and maps completions back to crypto callbacks.

Risks: many request paths depend on strict alignment and size checks; null-cipher HMAC mode uses custom output verification rules; fallback allocation and hardware-context init are per-transform and must unwind correctly; request builders directly manipulate scatterlists and temporary buffers.

Study notes: separate the code into four concerns: transform init/exit, setkey/authsize handling, request list construction, and final algorithm registration. The device-selection policy is intentionally simple: first registered device, queue chosen by CPU modulo queue count.
