# HV network waveforms, Kilauea summit, 2018-05-08 and 2018-05-09 (miniSEED)

`hv-waveforms.tar.xz` (release `v1`) holds 139 miniSEED files, channels HH? and EH?, recorded by the Hawaiian Volcano Observatory Network (HV):

- `continuous/HV.<station>.mseed`: 30 stations, continuous data of 2018-05-09 00:00-12:00 UTC.
- `calibration/waveforms/<eventid>.mseed`: 109 event windows of 2018-05-08, each from 15 s before to 60 s after the origin time of a USGS ComCat HVO event (`<eventid>` is the ComCat event id).

Extract with `tar -xJf hv-waveforms.tar.xz`. `SHA256SUMS` lists every file under the path `/app/data/` where the consuming image puts it; to check the files extracted in the current directory, run `sed 's#  /app/data/#  #' SHA256SUMS | sha256sum -c -`.

| File | sha256 |
|---|---|
| hv-waveforms.tar.xz | e04793c636362d6fbbfee7cea3c1bf94d48860788d223cc799f5b69fcb1c6534 |

The archive is reproducible: tar with sorted names, owner 0, mtime 0, mode 0644, compressed with single-threaded `xz -6`.

## Source and licence

Waveforms of network HV (USGS Hawaiian Volcano Observatory), doi:10.7914/SN/HV, downloaded on 2026-12-05 from the EarthScope (SAGE) FDSN dataselect service, https://service.earthscope.org/fdsnws/dataselect/1/.
HV declares no licence, so EarthScope distributes it under CC BY 4.0 (https://docs.earthscope.org/sponsored-open-data, https://creativecommons.org/licenses/by/4.0/); HV is also USGS-produced data (US public domain).
These files are distributed under CC BY 4.0.

Attribution: USGS Hawaiian Volcano Observatory, Hawaiian Volcano Observatory Network (HV), doi:10.7914/SN/HV; data from the EarthScope Consortium (SAGE).

Event times for the calibration windows come from the USGS ComCat earthquake catalog, https://earthquake.usgs.gov/fdsnws/event/1/ (US public domain).

Changes made to the original data: the continuous files are trimmed to 2018-05-09 00:00-12:00 UTC and rewritten as Steim2 miniSEED (4096-byte records); the calibration windows are the files as downloaded. No filtering, no resampling, no gain changes.
