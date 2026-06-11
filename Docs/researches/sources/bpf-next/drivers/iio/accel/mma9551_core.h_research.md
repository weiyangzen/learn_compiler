# Research: sources/bpf-next/drivers/iio/accel/mma9551_core.h

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/mma9551_core.h`
Purpose: shared MMA9551/MMA9553 header describing application IDs, GPIO numbering, common accel channel macro, autosuspend delay, and exported helper prototypes.

- Defines application IDs for VERSION, GPIO, AFE, TILT, SLEEP_WAKE, PEDOMETER, RSC, and `NONE`.
- `MMA9551_ACCEL_CHANNEL(axis)` standardizes accel channel declarations reused by both frontend drivers.
- Declares all mailbox/helper APIs from `mma9551_core.c`.
- Integration role: stable internal API boundary for MMA955x family drivers using namespace `IIO_MMA9551`.
- Study note: `MMA9551_RSC_PED` shows reset control is application-bitmask based, not simple register-index based.
