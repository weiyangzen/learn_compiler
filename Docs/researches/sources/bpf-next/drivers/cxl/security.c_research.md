# Research: sources/bpf-next/drivers/cxl/security.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/security.c`
- Implements libnvdimm security operations on top of CXL mailbox security commands.
- Important symbols: `cxl_pmem_get_security_flags()`, change/disable/unlock/freeze/erase helpers, and exported `cxl_security_ops`.
- Integration role: `pmem.c` passes `cxl_security_ops` into `__nvdimm_create()`, making standard NVDIMM security sysfs/ioctl flows backed by CXL mailbox transport.
- Risks / study notes: security state is cached from the last `GET_SECURITY_STATE` response but no extra synchronization is visible here. Payload formatting must match NVDIMM passphrase lengths exactly. Return codes are transport-level only; higher semantic policy lives elsewhere.
