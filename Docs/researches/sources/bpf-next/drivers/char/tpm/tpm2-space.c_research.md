# Research: sources/bpf-next/drivers/char/tpm/tpm2-space.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm2-space.c`
- Implements TPM2 resource-manager “space” virtualization: save/load contexts and sessions, map physical transient handles to virtual handles, and maintain per-file TPM state.
- Key symbols: `tpm2_init_space()`, `tpm2_del_space()`, `tpm2_prepare_space()`, `tpm2_commit_space()`, `tpm2_save_context()`, `tpm2_load_context()`, `tpm2_flush_space()`, and `tpm_devs_add()/remove()`.
- Dependencies: TPM2 context commands, command-attribute table from `tpm2_get_cc_attrs_tbl()`, `struct tpm_space` backing buffers, and the `tpmrm` device class.
- Integration role: core of `/dev/tpmrmX` semantics and used in common char-device transmit logic when a `tpm_space` is attached.
- Risks/study notes: handle remapping is table-driven and fragile to malformed commands/responses; save/load failures can flush the entire space to recover consistency.
