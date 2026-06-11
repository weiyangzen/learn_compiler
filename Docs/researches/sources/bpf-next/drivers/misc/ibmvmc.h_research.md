# Research: sources/bpf-next/drivers/misc/ibmvmc.h

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/ibmvmc.h`
- Purpose: shared protocol/header definitions for the IBM VMC driver.
- Important symbols:
  - Limits/defaults: `MIN/MAX_*`, `DEFAULT_*`, `HMC_ID_LEN`.
  - UAPI-ish pieces: ioctl numbers `VMC_IOCTL_*`, `ibmvmc_query_struct`.
  - Wire protocol enums/constants: `VMC_MSG_*`, status codes, buffer ownership.
  - State enums: `enum ibmvmc_states`, `enum ibmhmc_states`.
  - Core structs: `ibmvmc_buffer`, `ibmvmc_admin_crq_msg`, `ibmvmc_crq_msg`, `crq_queue`, `crq_server_adapter`, `ibmvmc_hmc`, `ibmvmc_file_session`.
- Dependencies/integration:
  - Pulls in Linux types and VIO support.
  - Encodes CRQ message layout including big-endian fields used directly by hypervisor transport code.
- Risks:
  - Struct layout is protocol-critical; field order/endianness changes would break CRQ interoperability.
  - `ibmvmc_hmc` embeds fixed-size buffer arrays, so negotiated runtime limits must stay within these compile-time maxima.
- Study notes:
  - This file is the contract between file ops, CRQ processing, and hypervisor-facing packet formatting.
  - `ibmvmc_query_struct` is the only clearly user-consumed structure visible here.
