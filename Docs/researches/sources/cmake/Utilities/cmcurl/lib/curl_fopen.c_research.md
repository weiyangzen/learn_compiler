# Research: sources/cmake/Utilities/cmcurl/lib/curl_fopen.c
## Purpose
Creates temporary output files for safe atomic replacement of persistent curl state such as cookies, HSTS, or alt-svc data. It avoids partial writes to the target file by writing to a temp path first and renaming later.

## Important APIs/Data Structures
The exported function is `Curl_fopen()`. Internally, `dirslash()` extracts the directory prefix from the destination path, and `Curl_fopen()` uses `Curl_rand_alnum()` to generate a unique temporary basename before opening it with exclusive create flags.

## Control Flow
On non-Windows platforms the function first probes the target file to inherit safe mode bits when appropriate. It then generates random bytes, builds `<dir><random>.tmp`, opens the file with `O_EXCL`, converts the descriptor to a `FILE *`, and returns both the stream and temp path. Failures close descriptors and unlink any temp file already created.

## Dependencies
The code depends on `urldata.h`, `rand.h`, and the `curlx` fopen/stat/open/fdopen wrappers. Platform behavior varies through `_WIN32`, Android, DOS/OS2, and POSIX stat/uid support.

## Integration Points
Persistent-state writers such as the cookie jar use this helper so they can write out a complete file and only then rename it over the real target. That makes the helper part of curl's durability and corruption-avoidance strategy for stateful features.

## Risks
Permissions inheritance is intentionally conservative, but ownership and mode differences still vary by platform. Temp-name generation depends on randomness and directory accessibility, and rename/unlink cleanup must be correct to avoid leaving orphan temp files behind.

## Test/Build Signals
Compilation is enabled when any of cookies, alt-svc, or HSTS are enabled. Platform branches for Windows and Android are explicit build signals, and behavior worth testing includes directory targets, permission inheritance, temp-file collision handling, and cleanup after open/fdopen failure.
