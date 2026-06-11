# Research: sources/bpf-next/include/linux/cuda.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cuda.h`
Interface to the Apple CUDA microcontroller used for ADB/power/RTC services: discovery, request submission, polling, time readout, and RTC setting. It integrates old Macintosh platform support with RTC/ADB layers; the visible risk is varargs request construction in `cuda_request()`, which makes call-site byte counts and argument ordering part of the effective ABI.
