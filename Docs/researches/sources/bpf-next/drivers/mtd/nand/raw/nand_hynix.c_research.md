# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_hynix.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_hynix.c`
- Purpose: Hynix-specific ID decoding, ECC/scrambling requirement extraction, read-retry initialization, model-specific timing hooks, and ONFI param-page fixups.
- Important symbols/configuration: private state in `struct hynix_nand` and `struct hynix_read_retry`; read-retry plumbing in `hynix_nand_setup_read_retry()`, `hynix_read_rr_otp()`, `hynix_mlc_1xnm_rr_init()`; geometry/ECC/scrambling decode in `hynix_nand_decode_id()` and helpers; model quirks in `h27ucg8t2atrbc_choose_interface_config()` and `h27ucg8t2etrbc_init()`.
- Dependencies: generic raw NAND op helpers, manufacturer-private storage helpers, `dist3_pairing_scheme` from `nand_base.c`, ONFI timing helpers, and the manufacturer registration in `nand_ids.c`.
- Integration role: this is the Hynix policy layer for modern parts. It can override interface selection, require scrambling, install read-retry callbacks into `chip->ops`, and adjust pairing behavior for specific MLC/TLC devices.
- Risks: the code is highly datasheet-driven and ID-format-dependent. Visible bug risk: `hynix_nand_rr_init()` iterates over `hynix_mlc_1xnm_rr_otps` but passes `hynix_mlc_1xnm_rr_otps` instead of `&hynix_mlc_1xnm_rr_otps[i]`, so alternate OTP descriptors are not actually tried.
- Study notes: split the file into three concerns when reading it: ID decoding, read-retry OTP extraction with majority voting, and per-model quirks. `hynix_fixup_onfi_param_page()` is a narrow robustness patch for broken ONFI timing-mode reporting.
