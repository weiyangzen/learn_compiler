# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/trans-gen2.c

Source group: `group-002822-9a33e5623229`
Grouped report: `Docs/researches/groups/group-002822-9a33e5623229_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/trans-gen2.c`

- Purpose: gen2-specific transport bring-up/shutdown and firmware boot/reset orchestration for newer PCIe devices, especially AX210/BZ-class flows that rely on context-info v2, new reset handshakes, and LTR/IML-specific boot behavior.
- Important symbols/configuration:
  - `iwl_pcie_gen2_apm_init()` / `iwl_pcie_gen2_apm_stop()` are the gen2 APM power-state transitions.
  - `_iwl_trans_pcie_fw_reset_handshake()` sends the reset handshake through different doorbells/registers by family and waits on `fw_reset_waitq`.
  - `_iwl_trans_pcie_gen2_stop_device()` is the main stop path: handshake, disable interrupts/ICT, stop RX/TX, free paging/context info, reset, reconfigure MSI-X, and preserve RF-kill handling.
  - `iwl_pcie_gen2_nic_init()` performs APM init, op-mode NIC config, gen2 RX init, command/TX queue init, and shadow-register enable.
  - `iwl_trans_pcie_gen2_fw_alive()` finalizes post-ALIVE state: reset ICT, clear queue state, free boot-only context info, enable interrupts, check RF-kill, capture RF name, and read BZ `step_urm`.
  - `iwl_pcie_set_ltr()` and `iwl_pcie_spin_for_iml()` encode boot-time latency/IML workarounds; AX210 discrete has a special polling path because host cannot directly fix ROM LTR configuration.
  - `iwl_trans_pcie_gen2_start_fw()` is the central firmware-start routine, including TOP reset retries via `goto again`.
- Dependencies:
  - Relies on generic transport helpers from `trans.c` (`iwl_pcie_prepare_card_hw`, `_iwl_trans_pcie_start_hw`, IRQ sync, reset scheduling) plus gen2 RX/TX helpers.
  - Uses context-info alloc/free routines (`iwl_pcie_ctxt_info_*`, `_v2_*`) and op-mode error/reporting callbacks.
  - Reads and writes many family-specific CSRs/PRPHs for RF name decoding, LTR programming, ROM start, and CPU run control.
- Integration role:
  - This is the gen2 specialization layer above the common PCIe transport. It decides how to start firmware, stop the device, and recover from reset/TOP-reset events on newer hardware families.
  - It stitches together RX/TX init, firmware bootstrap metadata, ALIVE handling, and op-mode interaction under `trans_pcie->mutex`.
- Risks:
  - Reset/TOP-reset state machine is fragile: `fw_reset_state`, `do_top_reset`, `request_top_reset`, and context-info reuse must stay synchronized across interrupts and waitqueues.
  - The `goto again` restart path in `iwl_trans_pcie_gen2_start_fw()` re-enters early boot after TOP reset; resource lifetime mistakes here would be easy to introduce.
  - RF-kill is checked before and after firmware loading because interrupts are masked during sensitive windows; missing one check would misreport readiness.
  - LTR/IML behavior is hardware-specific and timing-sensitive; the AX210 polling workaround is explicitly a ROM bug workaround rather than a clean protocol.
- Study notes:
  - Read this file together with `trans.c`: common transport owns PCIe plumbing, while this file overrides start/stop/ALIVE logic for gen2 devices.
  - Focus on `iwl_trans_pcie_gen2_start_fw()` as the main control-flow spine.
  - `iwl_pcie_get_rf_name()` is mostly diagnostics, but it also shows how hardware IDs are translated into operator-visible RF names.
