# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.c`
- Purpose: main hardware implementation for device bring-up, firmware upload, control definition/commit, USB command transport, subdevice coordination, and the streaming state machine.
- Important symbols/configuration: module params (`ctlchg`, `procreload`, `tuner[]`, `video_std[]`, `tolerance[]`, `tv_freq`, `radio_freq`); static control table `control_defs[]`; dynamic MPEG controls from `mpeg_ids[]`; firmware loaders `pvr2_upload_firmware1/2`; state evaluators `state_eval_*`; USB control transport `pvr2_send_request_ex`; pipeline commit path `pvr2_hdw_commit_setup/execute`.
- Dependencies: local encoder/I2C/eeprom/std/debug/audio headers; V4L2 subdev APIs; cx2341x control helpers; USB bulk/control messaging; firmware loader.
- Integration role: central orchestrator used by probe/context code, sysfs/V4L wrappers, I2C core, stream layer, and subdevice-specific update hooks.
- Risks: very dense implicit state machine with timer-driven transitions and side effects. Errors in pathway/encoder/decoder ordering can stall or wedge capture. USB control path marks device unusable on many failures, so transient errors can cascade. `freqSelector` semantics are subtle and worth double-checking because radio/TV branches are easy to misread.
- Study notes: read in this order: `pvr2_hdw_create` -> `pvr2_hdw_setup_low` -> `pvr2_hdw_commit_execute` -> `pvr2_hdw_state_update/eval`. The control table and `VCREATE_FUNCS` macros explain most basic control storage.
