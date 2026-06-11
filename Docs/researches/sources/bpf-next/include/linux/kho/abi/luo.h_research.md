# Research: sources/bpf-next/include/linux/kho/abi/luo.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho/abi/luo.h`
- Purpose: stable ABI for the Live Update Orchestrator (LUO), built on KHO and using an FDT plus packed serialized structs to preserve session/file/global-object state across live updates.
- Important symbols/config: top-level compatibility is `LUO_FDT_COMPATIBLE` (`"luo-v1"`), entry name is `LUO_FDT_KHO_ENTRY_NAME` (`"LUO"`), and sub-ABIs are versioned separately (`LUO_FDT_SESSION_COMPATIBLE`, `LUO_FDT_FLB_COMPATIBLE`). Handler compatibility string lengths are fixed-size constants.
- Data layout/integration: packed structs include `luo_file_ser`, `luo_file_set_ser`, `luo_session_header_ser`, `luo_session_ser`, `luo_flb_header_ser`, and `luo_flb_ser`. FDT nodes point to physical addresses of these preserved blocks, which the new kernel is expected to interpret directly.
- Risks/study notes: comments repeatedly tie struct changes to compatibility-string bumps. This header depends on `<uapi/linux/liveupdate.h>` for session-name sizing. The ABI is intentionally simple and physical-address-based, so incorrect count/size/compatibility handling in readers would be hard failures rather than recoverable mismatches.
