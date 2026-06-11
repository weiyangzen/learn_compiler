# Research: sources/bpf-next/drivers/media/dvb-frontends/mxl692_defs.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mxl692_defs.h`
Protocol/ABI definition header for the Eagle/MxL692 family: opcode enums and string table, firmware packet sizing constants, power/demod/MPEG/QAM/ATSC enums, and many packed host-message payload/status structs. `mxl692.c` relies on this for checksum scope, endian-swapping decisions per opcode, and exact request/response layouts like `MXL_EAGLE_HOST_MSG_HEADER_T`, `MXL_EAGLE_DEV_VER_T`, `MXL_EAGLE_QAM_DEMOD_PARAMS_T`, and demod status/error structs. It serves as the private firmware API surface. Risks are duplicated macro definitions, mixed packed/unpacked structs, and a large unused surface area that makes it easy to misread which parts the current driver actually exercises.
