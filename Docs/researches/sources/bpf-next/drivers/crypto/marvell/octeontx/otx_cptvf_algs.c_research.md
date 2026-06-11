# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.c`
- Purpose: Linux crypto API frontend for OcteonTX VF-backed symmetric crypto and AEAD.
- Important symbols: device tables `se_devices`/`ae_devices`, request builders `create_*_list`, submission path `cpt_enc_dec` and `cpt_aead_enc_dec`, algorithm arrays `otx_cpt_skciphers` and `otx_cpt_aeads`, registration helpers `otx_cpt_crypto_init/exit`.
- Dependencies: Linux skcipher/aead/shash APIs, request-manager submission API, VF state, and hardware opcode/context definitions from `otx_cptvf_algs.h`.
- Integration role: transforms kernel crypto requests into CPT request-manager SG jobs, performs software-side HMAC ipad/opad preparation where needed, and registers/unregisters algorithms once enough VFs are present.
- Risks: many code paths assume SG elements are directly `sg_virt()`-accessible; null-cipher AEAD does explicit software tag comparison; global algorithm registration is keyed off device-count coordination and reference counts, so hotplug ordering matters.
- Study notes: SE devices are the ones that expose kernel crypto algorithms here; AE devices are tracked but not used for algorithm registration in this file.
