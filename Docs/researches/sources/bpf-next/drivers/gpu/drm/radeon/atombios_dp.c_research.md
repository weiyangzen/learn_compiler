# Research: sources/bpf-next/drivers/gpu/drm/radeon/atombios_dp.c

Source group: `group-001772-671602e3b18f`
Grouped report: `Docs/researches/groups/group-001772-671602e3b18f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_dp.c`
- Purpose: DisplayPort support built around AtomBIOS AUX transactions and software-managed link training.
- Important symbols:
  - `radeon_atom_copy_swap`: endian shim for Atom scratch buffers.
  - `radeon_process_aux_ch`, `radeon_dp_aux_transfer_atom`, `radeon_dp_aux_init`: AUX transport layer over Atom `ProcessAuxChannelTransaction`.
  - `radeon_dp_getdpcd`, `radeon_dp_probe_oui`, `radeon_dp_get_panel_mode`: sink capability discovery.
  - `radeon_dp_get_dp_link_config`, `radeon_dp_set_link_config`, `radeon_dp_mode_valid_helper`: lane/rate selection and mode admission.
  - `radeon_dp_link_train_*` and `radeon_dp_link_train`: source/sink programming, clock recovery, channel EQ, TP1/TP2/TP3 handling.
- Dependencies/configuration: uses `drm_dp_helper` extensively, Atom `DPEncoderService`, DIG encoder/transmitter helpers from encoder code, and `radeon_i2c_chan` AUX state.
- Integration role: sits between connector detection/capability parsing and encoder bring-up. Encoder DPMS-on paths call into link training after transmitter enable.
- Risks:
  - Atom AUX writes are limited to 12-byte payloads and reads to 16-byte payloads in this path; larger operations rely on caller chunking.
  - Training retries and delays are fixed and conservative; marginal links may still fail.
  - `dp_info.use_dpencoder` flips behavior based on Atom table revision, so firmware differences materially change training control flow.
- Study notes: read `radeon_dp_link_train()` together with encoder DPMS code. The split between source-side programming (`atombios_dig_*` / `DPEncoderService`) and sink-side DPCD writes is the key structure.
