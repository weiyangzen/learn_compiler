# Research: sources/bpf-next/include/media/rc-core.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/rc-core.h`
Purpose: core remote-control subsystem API and device model. It defines RC driver modes, scancode filters, LIRC file-handle state, the large `struct rc_dev`, registration APIs, raw IR event ingestion/encoding helpers, and small inline utilities like NEC byte-to-scancode conversion.  
Dependencies/integration: spans input subsystem, timers, FIFOs, LIRC, raw decoders/encoders, and device-model registration. Risk/study note: `rc_dev` is stateful and callback-heavy; protocol bitmasks, wakeup filtering, and timer-driven key lifecycle mean concurrency and state consistency are central.
