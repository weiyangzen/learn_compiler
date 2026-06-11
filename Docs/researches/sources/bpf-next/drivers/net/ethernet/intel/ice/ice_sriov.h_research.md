# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sriov.h

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sriov.h`
- Purpose: public SR-IOV interface and compile-time stubs for builds with or without `CONFIG_PCI_IOV`.
- Important symbols/configuration:
  - Resource/reset constants: `ICE_MIN_QS_PER_VF`, `ICE_NONQ_VECS_VF`, `ICE_NUM_VF_MSIX_*`, `ICE_MIN_INTR_PER_VF`, reset polling constants.
  - Exported APIs for VF configuration, stats, overflow/MDD handling, MSI-X accounting, and queue disable helpers.
  - Non-`CONFIG_PCI_IOV` section provides inline `-EOPNOTSUPP` or no-op fallbacks.
- Dependencies:
  - Pulls in VF library, virtchnl, and FDIR declarations needed by callers.
- Integration role:
  - Centralizes the SR-IOV-facing contract for the rest of the driver while preserving buildability when PCI IOV is disabled.
- Risks:
  - Callers must handle `-EOPNOTSUPP` correctly in non-SR-IOV builds.
  - Constants here implicitly shape queue/vector sizing policy in `ice_sriov.c`.
- Study notes:
  - This header is the quick map of what PF/VF control operations exist and which ones disappear behind `CONFIG_PCI_IOV`.
