# Research: sources/bpf-next/tools/usb/usbip/Makefile.am

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/Makefile.am`
**Purpose:** top-level Automake entry for usbip userspace utilities and library. **Important symbols/configuration:** `SUBDIRS := libsrc src`, exported headers under `@includedir@/usbip`, manpages `usbip.8` and `usbipd.8`. **Dependencies/integration:** drives recursive builds of the library and binaries. **Risks/study notes:** very small file; the installed public headers define the library’s external C surface.
