# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_prototype.h

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_prototype.h`
- Purpose: declares shared-code and admin-queue function prototypes used before full driver initialization and across module boundaries.
- Important symbols:
  - Admin queue lifecycle/API: `iavf_init_adminq`, `iavf_shutdown_adminq`, `iavf_clean_arq_element`, `iavf_asq_send_command`, `iavf_asq_done`.
  - Debug/status helpers: `iavf_debug_aq`, `iavf_check_asq_alive`, `iavf_aq_queue_shutdown`, `iavf_stat_str`.
  - RSS AQ helpers: `iavf_aq_set_rss_lut`, `iavf_aq_set_rss_key`.
  - PF messaging/config parsing: `iavf_vf_parse_hw_config`, `iavf_aq_send_msg_to_pf`.
- Dependencies/configuration:
  - Includes `iavf_type.h`, `iavf_alloc.h`, and Linux virtchnl ABI header `linux/avf/virtchnl.h`.
- Integration role:
  - Acts as the interface surface between `iavf_main.c` and the lower/shared admin-queue implementation.
  - Defines the PF/VF ABI touchpoints most central to initialization, RSS configuration, and command submission.
- Risks:
  - This file exposes low-level AQ and PF messaging entry points without policy; correctness is entirely in callers.
- Study notes:
  - Useful as a map of which services are expected from the shared hardware/adminq layer, but behavior details are not visible here.
