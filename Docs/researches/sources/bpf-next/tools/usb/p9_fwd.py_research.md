# Research: sources/bpf-next/tools/usb/p9_fwd.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/p9_fwd.py`
**Purpose:** forwards 9PFS traffic between a USB gadget interface and a TCP 9p server. **Important symbols:** `path_from_usb_dev()`, `Forwarder` with `c2s()`/`s2c()`, `list_usb()`, `connect()`, custom `TRACE` logging level, stats counters. **Dependencies/integration:** relies on `pyusb`, sysfs lookups, a gadget interface identified by class/subclass/protocol `0xFF/0xFF/0x09`, and a TCP server defaulting to `127.0.0.1:564`. **Risks/study notes:** `socket.send()` is used instead of `sendall()`, so partial sends are not handled; `recv(4)` assumes a full 4-byte header arrives at once; the sysfs path in `try_get_usb_str()` is address-based and brittle relative to normal USB topology names.
