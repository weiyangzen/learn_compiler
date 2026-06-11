# Research: sources/bpf-next/drivers/net/usb/pegasus.h

Source group: `group-002709-dbbd9dcec761`
Grouped report: `Docs/researches/groups/group-002709-dbbd9dcec761_research.md`

## `sources/bpf-next/drivers/net/usb/pegasus.h`
- Purpose: shared hardware/driver definition header for Pegasus devices, containing request codes, register indices, flags, timeouts, private structs, and the large supported-device table macro list.
- Important symbols/config: `pegasus_t` carries URBs, tasklet/work state, MII info, buffers, feature flags, and cached Ethernet registers; register enum (`EthCtrl*`, `Eprom*`, `Phy*`, `WakeupControl`, GPIO regs) maps the control protocol; feature flags like `PEGASUS_II` and `HAS_HOME_PNA` drive probe/setup branching.
- Dependencies: included both as a normal header and as a macro-expanded device table source inside `pegasus.c`. It depends on compile-time macro redefinition of `PEGASUS_DEV` / `PEGASUS_DEV_CLASS` to emit either declarations or device entries.
- Integration role: centralizes both binary interface constants and supported-USB-ID metadata. The macro trick lets one file define `usb_dev_id[]` descriptive entries and `pegasus_ids[]` USB match entries from the same source list.
- Risks: feature flags encode both GPIO reset defaults and hardware capabilities in one `private` field, so misuse is easy; the device table is long and vendor-quirk-heavy; comments imply some behavior depends on undocumented vendor differences rather than clean capability bits.
- Study notes: read this first when mapping the many magic register numbers in `pegasus.c`. The double-use macro list is the main structural pattern worth remembering.
