Keeping an idea of where we can all grab data from. Some sources need scraped, others make it easy.

### overall traversecity
* https://www.traversecity.com/includes/rest/plugins_events_events_by_date/find/?filter[dates.eventDate][$gte]=2017-04-20T04:00:00.000Z&filter[dates.eventDate][$lte]=2017-06-01T03:59:59.000Z&options[skip]=0&options[limit]=5&options[sort][date]=1&options[sort][rank]=1&options[sort][title]=1&options[fields][dates]=0&options[hooks][]=afterFind_listing&token=9d787eb144d2cb691461adef94735ef5
* http://www.downtowntc.com/events-attractions/event-calendar

### traverse ticker
* http://www.traverseticker.com/calendar
* http://www.traverseticker.com/calendar/month-view/start/2017-04-01
* http://www.traverseticker.com/calendar/get-event/wtd_id/33915

### misc
* https://www.stateandbijou.org/calendar
* https://www.grandtraverseresort.com/events
* https://www.cityoperahouse.org/events
* http://business.tcchamber.org/events/

Sometimes we'll have to fetch results differently:

http://mynorth.com/wp-admin/admin-ajax.php

`action:tribe_list`
`tribe-bar-geoloc-lat:44.7630567`
`tribe-bar-geoloc-lng:-85.62063169999999`
`tribe-bar-geoloc:Traverse+City`
`tribe-bar-date:2017-04-21`
`tribe_event_display:list`
`tribe_paged:2`
`tribe_dayofweek[]:7`
`//eventDate:2017-04-20`
`//featured:false`
`//hash:6f81449a1414823e459d722a2aafffbf`
