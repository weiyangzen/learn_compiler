# Research: sources/bpf-next/tools/testing/selftests/hid/hidraw.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/hidraw.c`
- Purpose: C kselftest suite for hidraw semantics on a synthetic UHID device, with focus on revocation, read/write/poll behavior, descriptor/info ioctls, feature/input/output report ioctls, and ioctl validation errors.
- Important symbols/config: fixture `hidraw`, helper `close_hidraw()`, compatibility definition for `HIDIOCREVOKE`, and tests spanning `HIDIOCGRDESCSIZE`, `HIDIOCGRDESC`, `HIDIOCGRAWINFO`, `HIDIOCGFEATURE`, `HIDIOCSFEATURE`, `HIDIOCGINPUT`, `HIDIOCSINPUT`, `HIDIOCGOUTPUT`, `HIDIOCSOUTPUT`, and string ioctls.
- Integration/risk/study: depends on `hid_common.h` for UHID setup and output-report synchronization. The suite is useful ABI documentation because it encodes expected errno values for malformed ioctl number/type/direction bits and for revoked descriptors (`ENODEV`, `ENOTTY`, `EINVAL`, `EIO`).
