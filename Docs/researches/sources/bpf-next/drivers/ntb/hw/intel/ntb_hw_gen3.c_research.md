# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.c

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.c`
Adds Skylake/Gen3-specific register layout, B2B setup, interrupt-vector remapping, and NTB ops overrides on top of the shared Intel NTB framework.

- `gen3_reg`, `gen3_pri_reg`, `gen3_b2b_reg`, and `gen3_sec_xlat` provide the Gen3 vtable/register description consumed by common helpers from `ntb_hw_gen1.c`.
- `gen3_poll_link` clears the link-status interrupt through the doorbell-clear register and refreshes cached `lnk_sta` from PCI config space.
- `gen3_init_isr` reprograms interrupt-vector routing because hardware comes up with vectors shifted (`1-32,0`); this aligns doorbell bits and MSI-X vectors before delegating to shared `ndev_init_isr`.
- `gen3_init_ntb` supports only B2B topologies in this visible code. It sets MW/SPAD/DB counts, handles the vector-32 hardware quirk, configures zero-length incoming windows for B2B setup, and enables secondary-side memory/mastering.
- `gen3_init_dev` reads the legacy PPD byte via `XEON_PPD_OFFSET`, derives topology with the shared `xeon_ppd_topo`, forces `NTB_HWERR_MSIX_VECTOR32_BAD`, and then initializes hardware plus interrupts.
- Gen3 overrides several NTB API semantics: `intel_ntb3_mw_set_trans` programs paired local/endpoint limits, `intel_ntb3_peer_db_addr` exposes per-bit DB addresses, `intel_ntb3_peer_db_set` uses per-bit writes, and `intel_ntb3_db_read`/`intel_ntb3_db_clear` operate on the interrupt-status/clear register rather than the bell register.
- `ndev_ntb3_debugfs_read` prints Gen3-specific translation and error registers.
- Dependencies/integration: uses common Intel abstractions from `ntb_hw_intel.h` and helper functions/errata definitions from `ntb_hw_gen1.h`.
- Risks: only B2B topology is handled here; non-B2B Gen3 devices would reject probe based on visible code. The explicit vector remap and DB link-mask workaround are hardware-specific and easy to break if register counts change.
- Study notes: compare this file directly against Gen1 to see what truly changed between generations: mostly DB semantics, translation-register layout, and IRQ routing.
