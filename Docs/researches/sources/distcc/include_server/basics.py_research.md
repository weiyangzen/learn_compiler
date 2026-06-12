# Research: sources/distcc/include_server/basics.py

## Purpose
`basics.py` is the common low-level support module for the distcc pump include server. It centralizes temporary-root management, timing limits, debug controls, file-language metadata, exceptions, and a few path helpers.

## Important APIs/Data Structures
- `ClientRootKeeper` manages per-generation client temp roots and cleanup of abandoned roots.
- Global constants define quotas and modes: `MAX_COMPONENTS_IN_SERVER_ROOT`, `USER_TIME_QUOTA`, `USER_TIME_QUOTA_CHECK_INTERVAL_TIME`, `SIMPLE`, `MEMOIZING`, `GC_THRESHOLD`, and debug bit flags.
- Mutable option globals (`opt_algorithm`, `opt_debug_pattern`, `opt_exact_analysis`, `opt_statistics`, `opt_unsafe_absolute_includes`, etc.) act as process-wide configuration.
- `Stamp` returns a `(mtime, inode, dev)` tuple for change detection.
- `LANGUAGES` and `TRANSLATION_UNIT_MAP` encode recognized source/preprocessed suffixes.
- Exceptions include `Error`, `NotCoveredError`, `NotCoveredTimeOutError`, and `SignalSIGTERM`.
- `IncludeAnalyzerTimer` wraps SIGALRM-based user-time quota enforcement.
- Utility functions `Debug`, `RaiseSignalSIGTERM`, and `SafeNormPath` support diagnostics and safe path normalization.

## Control Flow
`ClientRootKeeper.__init__` chooses a temp base from `DISTCC_CLIENT_TMP`, `/dev/shm`, or `/tmp`, while enforcing an absolute path with at most two levels so the generated client root has exactly three components after optional `/padding`. `ClientRootMakedir` creates a unique generation directory, `CleanOutClientRoots` removes roots for a PID, and `CleanOutOthers` scans for abandoned roots by extracting PIDs from directory names and checking whether those processes still exist. `IncludeAnalyzerTimer` installs a SIGALRM handler that periodically compares consumed user CPU time against `USER_TIME_QUOTA`, raising `NotCoveredTimeOutError` or rescheduling the alarm.

## Dependencies
- Standard modules `glob`, `os.path`, `resource`, `signal`, `shutil`, `sys`, and `tempfile`.
- OS features such as `/dev/shm`, process groups, `stat`, and Unix signals.

## Integration Points
- Imported broadly by the include-server subsystem as the shared source of options, errors, timing behavior, language mapping, and root-directory conventions.
- The temp-root layout is part of the protocol between the include server and distcc client/server paths.
- Tests in `basics_test.py` directly exercise `ClientRootKeeper`.

## Risks
- Extensive module-level mutable state makes behavior process-global and hard to isolate.
- Signal-based timers can interact badly with I/O and non-Unix environments; the file itself contains a FIXME acknowledging this.
- `CleanOutOthers` assumes directory naming conventions and enough permissions to remove stale roots.
- Debug printing contains an odd `print(sys.stderr, ...)` branch in `DEBUG_TRACE1`, suggesting a formatting bug.

## Test/Build Signals
Direct test coverage exists in `include_server/basics_test.py` for temp-root validation and cleanup. Additional signals come from successful include-server runs under pump mode, especially around temp-root creation and timeout handling.
