# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.c`
- Purpose: Qualcomm QDSP6 ADM (Audio Device Manager) client driver handling COPP lifecycle and ASM-to-AFE routing via APR.
- Important symbols:
  - `struct q6copp`: per-open COPP state with refcount, DSP-assigned COPP ID, port/topology/rate/bit-width metadata, waitqueue, and result storage.
  - `struct q6adm`: global service state with APR handle, COPP bitmap/list, locks, and matrix-map wait/result.
  - Commands: `q6adm_open()`, `q6adm_close()`, `q6adm_matrix_map()`, internal `q6adm_device_open()` / `_close()`.
- Core flow: `q6adm_open()` looks for a matching existing COPP, else allocates a slot, sends `ADM_CMD_DEVICE_OPEN_V5`, and waits for `ADM_CMDRSP_DEVICE_OPEN_V5`; `q6adm_matrix_map()` sends session-to-COPP routing; callback updates per-COPP or global results.
- Dependencies: APR transport, Q6 core info, AFE port mapping, channel mapping helper, DSP errno definitions, OF child population.
- Integration role: bridges ALSA/Q6 frontends to DSP-side audio processing paths by creating and routing COPPs.
- Risks:
  - `q6adm_find_matching_copp()` ignores `channel_mode` and `acdb_id` even though both are part of `q6adm_open()` inputs and `struct q6copp`.
  - The same matcher can `kref_get()` multiple matching entries because it never breaks after finding one.
  - `q6adm_open()` only rejects negative `port_id`; upper-bound validation is left implicit.
- Study notes: token packing (`port_id << 16 | copp_idx`) is key to correlating APR responses back to COPP instances.
